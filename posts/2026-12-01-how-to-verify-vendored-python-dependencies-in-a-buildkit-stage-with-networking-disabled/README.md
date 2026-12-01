# How to Verify Vendored Python Dependencies in a BuildKit Stage with Networking Disabled

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Docker, BuildKit, Python, Air-Gapped

Description: Test a Python wheelhouse inside an isolated BuildKit RUN step, require locked hashes, and distinguish dependency installation checks from a fully offline build.

---

A directory full of wheels is useful evidence, but it does not prove that a Python application can install without a package index. A transitive dependency may be missing, the wheels may target a different Python ABI, or pip may quietly use an existing cache.

Add a dedicated BuildKit stage that installs into a fresh virtual environment with networking disabled. Make that stage fail when the transferred dependency set is incomplete.

## Prepare a complete, platform-matched wheelhouse

Prepare dependencies on a connected system matching the target operating system, architecture, Python version, and ABI. The input should be a reviewed requirements file with exact package versions and hashes for every dependency, including transitive dependencies.

A Linux Python 3.12 wheelhouse is not interchangeable with a macOS Python 3.12 wheelhouse. Native extensions also depend on compatible system libraries. If you support multiple target platforms, prepare and test each one.

Use wheels only for this verification pattern. Source distributions can require compilers and isolated build dependencies, creating another offline dependency problem. Build and review those wheels ahead of time if necessary.

The build context should include:

```text
Dockerfile
requirements.lock
wheelhouse/
    package_a-...whl
    package_b-...whl
```

Check `.dockerignore` rules as well. A wheel that exists on the client but is excluded from the context cannot be copied into the stage.

## Install in a fresh environment with no network

This Dockerfile expects `PYTHON_BASE` to be a reviewed internal Python image reference pinned by digest. The image must already include Python's `venv` support and pip bootstrapping resources.

```dockerfile
ARG PYTHON_BASE
FROM ${PYTHON_BASE} AS verify-wheels

WORKDIR /verify
COPY requirements.lock ./requirements.lock
COPY wheelhouse/ ./wheelhouse/

RUN --network=none python -m venv /opt/venv
RUN --network=none /opt/venv/bin/python -m pip install \
    --disable-pip-version-check \
    --no-cache-dir \
    --ignore-installed \
    --no-index \
    --find-links=/verify/wheelhouse \
    --only-binary=:all: \
    --require-hashes \
    --requirement /verify/requirements.lock
RUN --network=none /opt/venv/bin/python -m pip check
```

Docker documents [`RUN --network=none`](https://docs.docker.com/reference/dockerfile/#run---networknone) as running that instruction without external network access; a loopback interface still exists. It is a per-instruction execution setting, so apply it to each step that must remain disconnected.

The pip flags serve different purposes:

| Setting | What it checks or constrains |
| --- | --- |
| `--no-index` | Avoids package-index lookup |
| `--find-links` | Supplies the local wheel directory |
| `--only-binary=:all:` | Refuses source distributions |
| `--require-hashes` | Requires approved hashes and pinned dependency inputs |
| `--no-cache-dir` | Avoids pip's persistent cache masking missing artifacts |
| `--ignore-installed` | Requires candidates even for packages seeded into the fresh environment |

These options are defined in the [pip install reference](https://pip.pypa.io/en/stable/cli/pip_install/) and [secure-install guidance](https://pip.pypa.io/en/stable/topics/secure-installs/).

A fresh virtual environment can still contain seeded packages such as pip, and setuptools with some Python versions. `--ignore-installed` prevents those installed distributions from satisfying the requirements without a wheelhouse candidate. Use this flag only in the disposable verification environment shown here.

Review the lockfile itself. `--no-index` does not turn a direct HTTPS or VCS requirement into a local file. Network isolation makes an attempted remote fetch fail, but removing such references from the intended offline input is clearer.

## Force the verification stage to execute

Use a frontend supporting the Dockerfile features above. In an air-gapped environment, the frontend must also be mirrored. This command selects an approved internal frontend and bypasses cached build results for the named verification stage:

```bash
: "${PYTHON_BASE:?Set the pinned internal Python image reference}"
: "${DOCKERFILE_FRONTEND:?Set the pinned internal frontend image reference}"

docker buildx build --builder airgap-builder \
  --build-arg "PYTHON_BASE=$PYTHON_BASE" \
  --build-arg "BUILDKIT_SYNTAX=$DOCKERFILE_FRONTEND" \
  --target verify-wheels \
  --no-cache-filter verify-wheels \
  --progress=plain \
  .
```

A cached successful `RUN` does not demonstrate that today's wheelhouse can install on a clean execution. `--no-cache-filter` is documented in the [Buildx build reference](https://docs.docker.com/reference/cli/docker/buildx/build/#no-cache-filter).

Keep the virtual environment fresh and avoid pip cache mounts in this stage. Record the Python and pip versions from the approved base so failures can be compared across toolchain updates.

## Interpret failures and add an application check

A missing matching distribution usually means the wheelhouse lacks the requested version or a compatible platform wheel. A hash mismatch means the supplied file does not match an approved hash. Neither is a reason to enable an online fallback during the verification build.

[`pip check`](https://pip.pypa.io/en/stable/cli/pip_check/) validates installed dependency requirements. It does not load every native extension or exercise the application. Add an offline smoke test for your actual critical imports and startup behavior. For example, an application depending on requests could add:

```dockerfile
RUN --network=none /opt/venv/bin/python -c "import requests; print(requests.__version__)"
```

Use your real imports, including native modules where applicable. Do not let the smoke test contact external services merely to prove installation worked.

Finally, test the complete build with public egress blocked. `RUN --network=none` does not prevent BuildKit from resolving a frontend, pulling a base image, fetching a remote context, or contacting an output registry outside that RUN step. The verification stage proves a specific dependency-installation property; the complete offline build tests the rest of the artifact set.
