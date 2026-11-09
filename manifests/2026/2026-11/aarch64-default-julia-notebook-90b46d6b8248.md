# Build manifest for image: julia-notebook:90b46d6b8248

## Build Info

- Build timestamp: 2026-11-09T11:17:25Z
- Docker image: `quay.io/mathbunnyru/julia-notebook:90b46d6b8248`
- Docker image size: 4.89GB
- Git commit SHA: [90b46d6b8248d6c6e85ba4015b96a58671c3729a](https://github.com/mathbunnyru/docker-stacks/commit/90b46d6b8248d6c6e85ba4015b96a58671c3729a)
- Git commit message:

```text
[pre-commit.ci] pre-commit autoupdate (#2610)

* [pre-commit.ci] pre-commit autoupdate

updates:
- [github.com/asottile/pyupgrade: 75992aaa40730136014f34227e0135f63fc951b4 → f22ea0651f4355c655cc581f67813c991c74a312](https://github.com/asottile/pyupgrade/compare/75992aaa40730136014f34227e0135f63fc951b4...f22ea0651f4355c655cc581f67813c991c74a312)
- [github.com/PyCQA/isort: 9f905615631c545f5aea2516508109350d1d2f7d → 5d9c96196def28a1819b6a755a669ec0a3add6aa](https://github.com/PyCQA/isort/compare/9f905615631c545f5aea2516508109350d1d2f7d...5d9c96196def28a1819b6a755a669ec0a3add6aa)
- [github.com/psf/black-pre-commit-mirror: 96ae3e5802f3fe2d551e703e18f0a367d1a81ac2 → a5439e9af2ff9371297bb1a76a01b8ad17989b88](https://github.com/psf/black-pre-commit-mirror/compare/96ae3e5802f3fe2d551e703e18f0a367d1a81ac2...a5439e9af2ff9371297bb1a76a01b8ad17989b88)
- [github.com/pre-commit/mirrors-mypy: 2834ec6639549dd6796205c8f011dedcd587288b → ad26ebfa797fcb9b8f83275937c1c1d6e126719c](https://github.com/pre-commit/mirrors-mypy/compare/2834ec6639549dd6796205c8f011dedcd587288b...ad26ebfa797fcb9b8f83275937c1c1d6e126719c)
- [github.com/rbubley/mirrors-prettier: ef4a397f916211b4a39ccf9d3d9cbb6562157251 → 331f33fa4dfbcbca7c3da3620c137fde0faab273](https://github.com/rbubley/mirrors-prettier/compare/ef4a397f916211b4a39ccf9d3d9cbb6562157251...331f33fa4dfbcbca7c3da3620c137fde0faab273)
- [github.com/astral-sh/ruff-pre-commit: f12be1ebaa5351c1fc76472de98db2c3446c8253 → 25bcf95026b96e2dd3c0aec3090c3d6ef6ca2e6c](https://github.com/astral-sh/ruff-pre-commit/compare/f12be1ebaa5351c1fc76472de98db2c3446c8253...25bcf95026b96e2dd3c0aec3090c3d6ef6ca2e6c)
- [github.com/PyCQA/flake8: cfbbfdeb2391c14a37e101e92a77f54f329e1726 → 960c1d286190804104f7255b97da034446fdaac3](https://github.com/PyCQA/flake8/compare/cfbbfdeb2391c14a37e101e92a77f54f329e1726...960c1d286190804104f7255b97da034446fdaac3)
- [github.com/DavidAnson/markdownlint-cli2: 916ad0aaa108c64d294101002066f530ea170b10 → 341e2a331ba578029e66c2e01183e7a6b5ca9ab4](https://github.com/DavidAnson/markdownlint-cli2/compare/916ad0aaa108c64d294101002066f530ea170b10...341e2a331ba578029e66c2e01183e7a6b5ca9ab4)

* [pre-commit.ci] auto fixes from pre-commit.com hooks

for more information, see https://pre-commit.ci

---------

Co-authored-by: pre-commit-ci[bot] <66853113+pre-commit-ci[bot]@users.noreply.github.com>
```

## Python Packages

Python 3.13.18

`conda info`:

```text
     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 26.9.4
    conda-build version : not installed
         python version : 3.13.18.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=neoverse_n2
                          __conda=26.9.4=0
                          __glibc=2.43=0
                          __linux=7.0.0=0
                          __unix=0=0
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-aarch64
                          https://conda.anaconda.org/conda-forge/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
          notices cache : /home/jovyan/.cache/conda/notices
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
    temporary directory : /tmp
               platform : linux-aarch64
             user-agent : conda/26.9.4 requests/2.34.2 CPython/3.13.18 Linux/7.0.0-1019-azure ubuntu/26.04.1 glibc/2.43 solver/libmamba conda-libmamba-solver/26.10.1 libmambapy/2.10.0
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

`mamba info`:

```text
       libmamba version : 2.10.0
          mamba version : 2.10.0
           curl version : libcurl/8.23.0 OpenSSL/3.6.5 zlib/1.3.2 zstd/1.5.7 libpsl/0.23.1 libssh2/1.11.1 nghttp2/1.71.0 mit-krb5/1.22.2
     libarchive version : libarchive 3.8.11 zlib/1.3.2 liblzma/5.8.3 bz2lib/1.0.8 liblz4/1.10.0 libzstd/1.5.7 liblzo2/2.10 libxml2/2.15.4 openssl/3.5.9 libb2/bundled
       envs directories : /opt/conda/envs
          package cache : /opt/conda/pkgs
                          /home/jovyan/.mamba/pkgs
            environment : base
           env location : /opt/conda
      user config files : /home/jovyan/.mambarc
 populated config files : /opt/conda/.condarc
       virtual packages : __unix=0=0
                          __linux=7.0.0=0
                          __glibc=2.43=0
                          __archspec=1=aarch64
               channels : https://conda.anaconda.org/conda-forge/linux-aarch64
                          https://conda.anaconda.org/conda-forge/noarch
       base environment : /opt/conda
               platform : linux-aarch64
```

`mamba list`:

```text
List of packages in environment: "/opt/conda"

  Name                           Version       Build                 Channel
──────────────────────────────────────────────────────────────────────────────────
  _openmp_mutex                  4.5           20_gnu                conda-forge
  _python_abi3_support           1.0           hd8ed1ab_3            conda-forge
  aiodns                         4.0.4         pyhcf101f3_0          conda-forge
  aiohappyeyeballs               2.7.1         pyhd8ed1ab_0          conda-forge
  aiohttp                        3.14.5        py313hd50f550_0       conda-forge
  aiosignal                      1.4.0         pyhd8ed1ab_0          conda-forge
  alembic                        1.20.1        pyh5ded981_0          conda-forge
  annotated-types                0.8.0         pyhd8ed1ab_0          conda-forge
  anyio                          4.16.0        pyh5ded981_1          conda-forge
  archspec                       0.2.6         pyhd8ed1ab_0          conda-forge
  argon2-cffi                    25.1.0        pyhd8ed1ab_0          conda-forge
  argon2-cffi-bindings           26.1.0        py313hc935821_2       conda-forge
  arrow                          1.4.0         pyhcf101f3_0          conda-forge
  asttokens                      3.0.2         pyhd8ed1ab_0          conda-forge
  async-lru                      2.4.0         pyh5ded981_0          conda-forge
  attrs                          26.1.0        pyhcf101f3_0          conda-forge
  babel                          2.18.0        pyhcf101f3_1          conda-forge
  backports.zstd                 1.8.0         py313hce7e084_1       conda-forge
  beautifulsoup4                 4.15.0        pyha770c72_0          conda-forge
  bleach                         6.4.0         pyhcf101f3_0          conda-forge
  bleach-with-css                6.4.0         hac0b51c_0            conda-forge
  blinker                        1.9.0         pyhff2d567_0          conda-forge
  boltons                        26.2.0        pyhd8ed1ab_0          conda-forge
  brotli-python                  1.2.1         py313hde08967_0       conda-forge
  bzip2                          1.0.8         h4777abc_10           conda-forge
  c-ares                         1.34.9        h29ee22c_0            conda-forge
  ca-certificates                2026.10.23    hbd8a1cb_0            conda-forge
  cached-property                2.0.1         pyhcf101f3_0          conda-forge
  cached_property                2.0.1         pyhcf101f3_0          conda-forge
  certifi                        2026.10.23    pyhd8ed1ab_3          conda-forge
  certipy                        0.2.3         pyhcf101f3_0          conda-forge
  cffi                           2.1.1         py313h17ab224_3       conda-forge
  charset-normalizer             3.5.1         pyhd8ed1ab_0          conda-forge
  colorama                       0.4.6         pyhd8ed1ab_1          conda-forge
  comm                           0.2.3         pyhe01879c_0          conda-forge
  conda                          26.9.4        py313h3193a41_1       conda-forge
  conda-index                    0.13.0        pyh5ded981_0          conda-forge
  conda-libmamba-solver          26.10.1       pyh5ded981_0          conda-forge
  conda-lockfiles                0.2.2         pyhd8ed1ab_0          conda-forge
  conda-package-handling         2.6.0         pyh5ded981_0          conda-forge
  conda-package-streaming        0.13.0        pyhd8ed1ab_0          conda-forge
  conda-pypi                     0.13.0        pyh5ded981_1          conda-forge
  conda-rattler-solver           26.10.2       pyh5ded981_0          conda-forge
  conda-self                     0.3.0         pyhd8ed1ab_0          conda-forge
  cpp-expected                   1.3.1         hdc560ac_1            conda-forge
  cpython                        3.13.18       py313hd8ed1ab_100     conda-forge
  cryptography                   50.0.2        py311h9269228_0       conda-forge
  debugpy                        1.8.22        py313h6aaf4cc_1       conda-forge
  defusedxml                     0.7.1         pyhd8ed1ab_0          conda-forge
  distro                         1.9.0         pyhd8ed1ab_1          conda-forge
  executing                      2.3.0         pyhd8ed1ab_0          conda-forge
  fmt                            12.1.0        h166da81_1            conda-forge
  fqdn                           1.6.0         pyh5ded981_0          conda-forge
  frozendict                     2.5.0         pyhb5810a6_0          conda-forge
  frozenlist                     1.8.0         py313h7da989e_1       conda-forge
  h11                            0.16.0        pyhcf101f3_1          conda-forge
  h2                             4.4.1         pyhcf101f3_0          conda-forge
  hpack                          4.2.0         pyhd8ed1ab_0          conda-forge
  httpcore                       1.0.9         pyh29332c3_0          conda-forge
  httpcore2                      2.16.0        pyh5ded981_0          conda-forge
  httpx                          0.28.1        pyhd8ed1ab_0          conda-forge
  httpx2                         2.16.0        pyh4fe4dc5_0          conda-forge
  hyperframe                     6.1.0         pyhd8ed1ab_0          conda-forge
  icu                            78.3          py311h3512406_2       conda-forge
  idna                           3.20          pyh5ded981_0          conda-forge
  importlib-metadata             10.0.0        pyh5ded981_0          conda-forge
  ipykernel                      7.4.0         pyh4a3486f_0          conda-forge
  ipython                        9.18.1        pyh53cf698_0          conda-forge
  ipython_genutils               0.2.0         pyhd8ed1ab_2          conda-forge
  ipython_pygments_lexers        1.1.1         pyhd8ed1ab_0          conda-forge
  isoduration                    20.11.0       pyhd8ed1ab_1          conda-forge
  jedi                           0.20.1        pyh5ded981_0          conda-forge
  jinja2                         3.1.6         pyhcf101f3_1          conda-forge
  json5                          0.17.3        pyhd8ed1ab_0          conda-forge
  jsonpointer                    3.10          pyh5ded981_0          conda-forge
  jsonschema                     4.26.0        pyhcf101f3_1          conda-forge
  jsonschema-specifications      2025.9.1      pyhcf101f3_0          conda-forge
  jsonschema-with-format-nongpl  4.26.0        hcf101f3_1            conda-forge
  jupyter-builder                1.2.4         pyh5ded981_0          conda-forge
  jupyter-lsp                    2.3.1         pyhcf101f3_0          conda-forge
  jupyter-pluto-proxy            0.1.2         pyhd8ed1ab_0          conda-forge
  jupyter-server-proxy           4.6.0         pyh5ded981_0          conda-forge
  jupyter_client                 8.10.0        pyhcf101f3_0          conda-forge
  jupyter_core                   5.9.1         pyhc90fa1f_0          conda-forge
  jupyter_events                 0.12.1        pyhcf101f3_0          conda-forge
  jupyter_server                 2.21.1        pyh5ded981_0          conda-forge
  jupyter_server_terminals       0.5.4         pyhcf101f3_0          conda-forge
  jupyterhub-base                6.2.0         pyh53cf698_0          conda-forge
  jupyterhub-singleuser          6.2.0         h5f2117e_0            conda-forge
  jupyterlab                     4.6.6         pyhd8ed1ab_0          conda-forge
  jupyterlab_pygments            0.3.0         pyhd8ed1ab_2          conda-forge
  jupyterlab_server              2.28.1        pyh5ded981_0          conda-forge
  keyutils                       1.6.3         h5bc82ec_1            conda-forge
  krb5                           1.22.2        h095d8e5_2            conda-forge
  lark                           1.3.1         pyhd8ed1ab_0          conda-forge
  ld_impl_linux-aarch64          2.46.1        default_h1979696_103  conda-forge
  libarchive                     3.8.11        gpl_h1204ebd_100      conda-forge
  libcurl                        8.23.0        h86273da_0            conda-forge
  libedit                        3.1.20260512  pl5321hc48eb74_0      conda-forge
  libev                          4.33          h80f16a2_3            conda-forge
  libexpat                       2.9.0         h4154aff_0            conda-forge
  libffi                         3.7.0         hdaad0be_1            conda-forge
  libgcc                         16.2.0        h205dda4_7            conda-forge
  libgomp                        16.2.0        h8acb6b2_7            conda-forge
  libiconv                       1.18          h1ea5142_3            conda-forge
  liblzma                        5.8.3         he30d5cf_1            conda-forge
  libmamba                       2.10.0        py313hb57f740_3       conda-forge
  libmamba-spdlog                2.10.0        h5b51a1f_3            conda-forge
  libmambapy                     2.10.0        py313h961c6c8_3       conda-forge
  libmpdec                       4.0.0         he30d5cf_2            conda-forge
  libmsgpack-c                   6.1.0         h7ac5ae9_7            conda-forge
  libnghttp2                     1.71.0        h0d23a54_0            conda-forge
  libpsl                         0.23.1        hb8431ed_1            conda-forge
  libpython                      3.13.18       h150030a_100_cp313    conda-forge
  libsodium                      1.0.22        h29ee22c_3            conda-forge
  libsolv                        0.7.41        h6e0bd25_0            conda-forge
  libsqlite                      3.54.1        h399dd60_0            conda-forge
  libssh2                        1.11.1        h7572e3e_1            conda-forge
  libstdcxx                      16.2.0        hef695bb_7            conda-forge
  libuuid                        2.42.4        hd6fdeab_1            conda-forge
  libxml2                        2.15.4        h92b9305_1            conda-forge
  libxml2-16                     2.15.4        h2e5089f_1            conda-forge
  libzlib                        1.3.2         hdc9db2a_3            conda-forge
  lz4-c                          1.10.0        hfb11796_2            conda-forge
  lzo                            2.10          h29ee22c_1003         conda-forge
  mako                           1.4.3         pyh5ded981_0          conda-forge
  mamba                          2.10.0        h36c825f_3            conda-forge
  markupsafe                     3.0.4         py313hd50f550_4       conda-forge
  matplotlib-inline              0.2.2         pyhd8ed1ab_0          conda-forge
  menuinst                       2.5.2         pyhba3e0a1_4          conda-forge
  mistune                        3.4.0         pyh5ded981_0          conda-forge
  msgpack-python                 1.2.4         py313hd336b04_0       conda-forge
  multidict                      7.2.1         py313h024482b_0       conda-forge
  nbclassic                      1.3.3         pyhcf101f3_0          conda-forge
  nbclient                       0.11.0        pyhcf101f3_1          conda-forge
  nbconvert-core                 7.17.2        pyh5ded981_0          conda-forge
  nbformat                       5.11.1        pyhcf101f3_0          conda-forge
  ncurses                        6.6           h2b6f883_1            conda-forge
  nest-asyncio                   1.6.0         pyhd8ed1ab_1          conda-forge
  nest-asyncio2                  1.7.4         pyh5ded981_0          conda-forge
  nlohmann_json-abi              3.12.0        h0f90c79_2            conda-forge
  notebook                       7.6.5         pyh5ded981_0          conda-forge
  notebook-shim                  0.2.4         pyhd8ed1ab_1          conda-forge
  oauthlib                       4.0.1         pyh5ded981_0          conda-forge
  openssl                        3.6.5         he6ad1d5_0            conda-forge
  overrides                      7.7.0         pyhd8ed1ab_1          conda-forge
  packaging                      26.3          pyhc364b38_0          conda-forge
  pamela                         1.2.0         pyhd8ed1ab_1          conda-forge
  pandocfilters                  1.5.1         pyh5ded981_0          conda-forge
  parso                          0.8.7         pyhcf101f3_0          conda-forge
  pexpect                        4.9.0         pyhd8ed1ab_1          conda-forge
  pip                            26.2.2        pyh145f28c_2          conda-forge
  platformdirs                   4.14.5        pyh5ded981_0          conda-forge
  pluggy                         1.7.0         pyh5ded981_0          conda-forge
  prometheus_client              0.26.0        pyhd8ed1ab_0          conda-forge
  prompt-toolkit                 3.0.53        pyha770c72_0          conda-forge
  propcache                      0.5.4         py313h024482b_3       conda-forge
  psutil                         7.2.2         py313he745173_3       conda-forge
  ptyprocess                     0.7.0         pyhd8ed1ab_1          conda-forge
  pure_eval                      0.2.4         pyhd8ed1ab_0          conda-forge
  py-rattler                     0.28.1        py311h40f29f8_0       conda-forge
  pybind11-abi                   11            hc364b38_1            conda-forge
  pycares                        5.2.1         py313h8b4c791_0       conda-forge
  pycosat                        0.6.6         py313hc935821_6       conda-forge
  pycparser                      3.12          pyh5ded981_1          conda-forge
  pydantic                       2.14.3        pyh5ded981_0          conda-forge
  pydantic-core                  2.50.4        py313h568d67c_0       conda-forge
  pygments                       2.21.0        pyhcf101f3_0          conda-forge
  pyjwt                          2.15.1        pyh5ded981_0          conda-forge
  pyproject_hooks                1.3.3         pyhd8ed1ab_0          conda-forge
  pysocks                        1.7.1         pyha55dd90_7          conda-forge
  python                         3.13.18       hd0fdf85_100_cp313    conda-forge
  python-abi3                    3.13          h9bebd56_3            conda-forge
  python-build                   1.6.1         pyhc364b38_0          conda-forge
  python-dateutil                4.0.0         pyh5ded981_0          conda-forge
  python-fastjsonschema          2.22.3        pyh5ded981_0          conda-forge
  python-gil                     3.13.18       h4df99d1_100          conda-forge
  python-installer               1.1.0         pyhe730653_0          conda-forge
  python-json-logger             4.2.0         pyhd8ed1ab_0          conda-forge
  python-tzdata                  2026.6        pyh5ded981_0          conda-forge
  python_abi                     3.13          9_cp313               conda-forge
  pyyaml                         6.0.3         py313hc2bfffb_3       conda-forge
  pyzmq                          27.3.0        py312h08ee891_0       conda-forge
  readline                       8.3           ha7194a6_1            conda-forge
  referencing                    0.37.0        pyhcf101f3_0          conda-forge
  reproc                         14.2.8.post0  hfb11796_0            conda-forge
  reproc-cpp                     14.2.8.post0  h63b641b_0            conda-forge
  requests                       2.34.2        pyhcf101f3_0          conda-forge
  rfc3339-validator              0.1.4         pyhd8ed1ab_1          conda-forge
  rfc3986-validator              0.1.1         pyh9f0ad1d_0          conda-forge
  rfc3987-syntax                 1.1.0         pyhe01879c_1          conda-forge
  rpds-py                        2026.9.1      py313h568d67c_0       conda-forge
  ruamel.yaml                    0.19.1        pyhcf101f3_0          conda-forge
  ruamel.yaml.clib               0.2.15        py313he745173_5       conda-forge
  send2trash                     2.1.0         pyha191276_1          conda-forge
  setuptools                     84.2.1        pyhe730653_0          conda-forge
  simdjson                       5.1.1         h45ce4d5_0            conda-forge
  simpervisor                    1.0.0         pyhd8ed1ab_1          conda-forge
  six                            1.17.0        pyhe01879c_1          conda-forge
  sniffio                        1.3.1         pyhd8ed1ab_2          conda-forge
  soupsieve                      4.0.1         pyhd8ed1ab_0          conda-forge
  spdlog                         1.17.0        hb3fff47_2            conda-forge
  sqlalchemy                     2.1.8         py313he745173_0       conda-forge
  stack_data                     0.6.3         pyhd8ed1ab_1          conda-forge
  terminado                      0.18.1        pyhc90fa1f_1          conda-forge
  tinycss2                       1.4.0         pyhd8ed1ab_0          conda-forge
  tk                             8.6.13        noxft_hf03c496_4      conda-forge
  tomli                          2.5.0         pyh5ded981_0          conda-forge
  tomli-w                        1.2.0         pyhd8ed1ab_0          conda-forge
  tornado                        6.6           py313he745173_0       conda-forge
  tqdm                           4.70.1        pyhfa0c392_0          conda-forge
  traitlets                      5.16.1        pyhcf101f3_0          conda-forge
  truststore                     0.10.5        pyh5ded981_0          conda-forge
  typing-extensions              4.16.0        h69aa097_0            conda-forge
  typing-inspection              0.4.5         pyh5ded981_0          conda-forge
  typing_extensions              4.16.0        pyhcf101f3_0          conda-forge
  typing_utils                   0.1.0         pyhd8ed1ab_1          conda-forge
  tzdata                         2026e         h5d301ff_0            conda-forge
  unearth                        0.19.0        pyhd8ed1ab_0          conda-forge
  uri-template                   1.3.0         pyhd8ed1ab_1          conda-forge
  urllib3                        2.8.0         pyhd8ed1ab_0          conda-forge
  wcwidth                        0.9.4         py311h7113396_0       conda-forge
  webcolors                      25.10.0       pyhd8ed1ab_0          conda-forge
  webencodings                   0.6.1         pyh5ded981_0          conda-forge
  websocket-client               1.9.2         pyh5ded981_1          conda-forge
  yaml                           0.2.5         h29ee22c_3            conda-forge
  yaml-cpp                       0.8.0         h7ac5ae9_1            conda-forge
  yarl                           1.25.1        py313h024482b_0       conda-forge
  zeromq                         4.3.5         h3469ab9_12           conda-forge
  zipp                           4.1.2         pyh5ded981_0          conda-forge
  zstd                           1.5.7         h9d15635_7            conda-forge
```

## Apt Packages

`apt list --installed`:

```text
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
adduser/now 3.153ubuntu1 all [installed,local]
apt/now 3.2.1ubuntu0.1 arm64 [installed,local]
base-files/now 14ubuntu6.3 arm64 [installed,local]
base-passwd/now 3.6.8 arm64 [installed,local]
bash/now 5.3-2ubuntu1 arm64 [installed,local]
bsdutils/now 1:2.41.3-3ubuntu2.2 arm64 [installed,local]
bzip2/now 1.0.8-6ubuntu0.1 arm64 [installed,local]
ca-certificates/now 20260816ubuntu0.26.04.2 all [installed,local]
coreutils-from-uutils/now 0.0.0~ubuntu25 all [installed,local]
coreutils/now 9.5-1ubuntu2+0.0.0~ubuntu25 all [installed,local]
curl/now 8.18.0-1ubuntu2.8 arm64 [installed,local]
dash/now 0.5.12-12ubuntu3 arm64 [installed,local]
debconf/now 1.5.92 all [installed,local]
debianutils/now 5.23.2build1 arm64 [installed,local]
diffutils/now 1:3.12-1ubuntu0.1 arm64 [installed,local]
dpkg/now 1.23.7ubuntu1 arm64 [installed,local]
e2fsprogs/now 1.47.2-3ubuntu4 arm64 [installed,local]
findutils/now 4.10.0-3build2 arm64 [installed,local]
fontconfig-config/now 2.17.1-3ubuntu1 arm64 [installed,local]
fonts-liberation/now 1:2.1.5-3build1 all [installed,local]
fonts-lmodern/now 2.005-1build1 all [installed,local]
gcc-16-base/now 16-20260322-1ubuntu1 arm64 [installed,local]
git-man/now 1:2.53.0-1ubuntu1.1 all [installed,local]
git/now 1:2.53.0-1ubuntu1.1 arm64 [installed,local]
gnu-coreutils/now 9.7-3ubuntu2.1 arm64 [installed,local]
gpgv/now 2.4.8-4ubuntu3.1 arm64 [installed,local]
grep/now 3.12-1 arm64 [installed,local]
gzip/now 1.14-1~exp2ubuntu1.1 arm64 [installed,local]
hostname/now 3.25build1 arm64 [installed,local]
init-system-helpers/now 1.69 all [installed,local]
less/now 668-1build1 arm64 [installed,local]
libacl1/now 2.3.2-2 arm64 [installed,local]
libapache-pom-java/now 33-2build1 all [installed,local]
libapparmor1/now 5.0.2-0ubuntu1~26.04.1 arm64 [installed,local]
libapt-pkg7.0/now 3.2.1ubuntu0.1 arm64 [installed,local]
libatomic1/now 16-20260322-1ubuntu1 arm64 [installed,local]
libattr1/now 1:2.5.2-4ubuntu0.1 arm64 [installed,local]
libaudit-common/now 1:4.1.2-1ubuntu0.1 all [installed,local]
libaudit1/now 1:4.1.2-1ubuntu0.1 arm64 [installed,local]
libblkid1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libbrotli1/now 1.2.0-3ubuntu0.1 arm64 [installed,local]
libbsd0/now 0.12.2-2build2 arm64 [installed,local]
libbz2-1.0/now 1.0.8-6ubuntu0.1 arm64 [installed,local]
libc-bin/now 2.43-2ubuntu2.4 arm64 [installed,local]
libc-gconv-modules-extra/now 2.43-2ubuntu2.4 arm64 [installed,local]
libc6/now 2.43-2ubuntu2.4 arm64 [installed,local]
libcairo2/now 1.18.4-3 arm64 [installed,local]
libcap-ng0/now 0.8.5-4build5 arm64 [installed,local]
libcbor0.10/now 0.10.2-2ubuntu3 arm64 [installed,local]
libcom-err2/now 1.47.2-3ubuntu4 arm64 [installed,local]
libcommons-logging-java/now 1.3.0-1ubuntu1 all [installed,local]
libcommons-parent-java/now 56-1build1 all [installed,local]
libcrypt1/now 1:4.5.1-1 arm64 [installed,local]
libcurl3t64-gnutls/now 8.18.0-1ubuntu2.8 arm64 [installed,local]
libcurl4t64/now 8.18.0-1ubuntu2.8 arm64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-10ubuntu1 arm64 [installed,local]
libdebconfclient0/now 0.280ubuntu1 arm64 [installed,local]
libedit2/now 3.1-20251016-1 arm64 [installed,local]
liberror-perl/now 0.17030-1 all [installed,local]
libexpat1/now 2.7.4-1ubuntu0.2 arm64 [installed,local]
libext2fs2t64/now 1.47.2-3ubuntu4 arm64 [installed,local]
libffi8/now 3.5.2-4 arm64 [installed,local]
libfido2-1/now 1.16.0-2build1 arm64 [installed,local]
libfontbox-java/now 1:1.8.16-5 all [installed,local]
libfontconfig1/now 2.17.1-3ubuntu1 arm64 [installed,local]
libfreetype6/now 2.14.2+dfsg-1ubuntu0.2 arm64 [installed,local]
libgcc-s1/now 16-20260322-1ubuntu1 arm64 [installed,local]
libgcrypt20/now 1.12.0-2ubuntu1.1 arm64 [installed,local]
libgdbm-compat4t64/now 1.26-1build1 arm64 [installed,local]
libgdbm6t64/now 1.26-1build1 arm64 [installed,local]
libglib2.0-0t64/now 2.88.0-1ubuntu0.1 arm64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-5ubuntu2 arm64 [installed,local]
libgnutls30t64/now 3.8.12-2ubuntu1.1 arm64 [installed,local]
libgpg-error0/now 1.58-2 arm64 [installed,local]
libgraphite2-3/now 1.3.14-11ubuntu1.1 arm64 [installed,local]
libgssapi-krb5-2/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
libharfbuzz0b/now 12.3.2-2 arm64 [installed,local]
libhogweed6t64/now 3.10.2-1 arm64 [installed,local]
libice6/now 2:1.1.1-1build1 arm64 [installed,local]
libicu78/now 78.2-2ubuntu1 arm64 [installed,local]
libidn2-0/now 2.3.8-4build1 arm64 [installed,local]
libk5crypto3/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
libkeyutils1/now 1.6.3-6ubuntu3 arm64 [installed,local]
libkpathsea6/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libkrb5-3/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
libkrb5support0/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
libldap-common/now 2.6.10+dfsg-1ubuntu5 all [installed,local]
libldap2/now 2.6.10+dfsg-1ubuntu5 arm64 [installed,local]
liblua5.4-0/now 5.4.8-1build1 arm64 [installed,local]
liblz4-1/now 1.10.0-8 arm64 [installed,local]
liblzma5/now 5.8.3-1ubuntu0.1 arm64 [installed,local]
libmd0/now 1.1.0-2build4 arm64 [installed,local]
libmount1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libmpfi0/now 1.5.4+ds-4build1 arm64 [installed,local]
libmpfr6/now 4.2.2-3 arm64 [installed,local]
libncursesw6/now 6.6+20251231-1 arm64 [installed,local]
libnettle8t64/now 3.10.2-1 arm64 [installed,local]
libnghttp2-14/now 1.68.0-2ubuntu0.2 arm64 [installed,local]
libnuma1/now 2.0.19-1build1 arm64 [installed,local]
libp11-kit0/now 0.26.2-2 arm64 [installed,local]
libpam-modules-bin/now 1.7.0-5ubuntu3.2 arm64 [installed,local]
libpam-modules/now 1.7.0-5ubuntu3.2 arm64 [installed,local]
libpam-runtime/now 1.7.0-5ubuntu3.2 all [installed,local]
libpam0g/now 1.7.0-5ubuntu3.2 arm64 [installed,local]
libpaper-utils/now 2.2.5-0.3maysync1 arm64 [installed,local]
libpaper2/now 2.2.5-0.3maysync1 arm64 [installed,local]
libpcre2-8-0/now 10.46-1ubuntu0.1 arm64 [installed,local]
libpdfbox-java/now 1:1.8.16-5 all [installed,local]
libperl5.40/now 5.40.1-7ubuntu0.3 arm64 [installed,local]
libpixman-1-0/now 0.46.4-1 arm64 [installed,local]
libpng16-16t64/now 1.6.57-1ubuntu0.1 arm64 [installed,local]
libpotrace0/now 1.16-2build2 arm64 [installed,local]
libproc2-0/now 2:4.0.4-9ubuntu1 arm64 [installed,local]
libpsl5t64/now 0.21.2-1.1build2 arm64 [installed,local]
libptexenc1/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libpython3-stdlib/now 3.14.3-0ubuntu2 arm64 [installed,local]
libpython3.14-minimal/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
libpython3.14-stdlib/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
libreadline8t64/now 8.3-4 arm64 [installed,local]
librtmp1/now 2.4+20151223.gitfa8646d.1-3 arm64 [installed,local]
libsasl2-2/now 2.1.28+dfsg1-9ubuntu3 arm64 [installed,local]
libsasl2-modules-db/now 2.1.28+dfsg1-9ubuntu3 arm64 [installed,local]
libseccomp2/now 2.6.0-2ubuntu5 arm64 [installed,local]
libselinux1/now 3.9-4build1 arm64 [installed,local]
libsemanage-common/now 3.9-1build1 all [installed,local]
libsemanage2/now 3.9-1build1 arm64 [installed,local]
libsepol2/now 3.9-2 arm64 [installed,local]
libsm6/now 2:1.2.6-1build1 arm64 [installed,local]
libsmartcols1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libsqlite3-0/now 3.46.1-9ubuntu0.3 arm64 [installed,local]
libss2/now 1.47.2-3ubuntu4 arm64 [installed,local]
libssh2-1t64/now 1.11.1-1ubuntu0.26.04.4 arm64 [installed,local]
libssl3t64/now 3.5.5-1ubuntu3.7 arm64 [installed,local]
libstdc++6/now 16-20260322-1ubuntu1 arm64 [installed,local]
libsynctex2/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libsystemd0/now 259.9-0ubuntu0.1 arm64 [installed,local]
libtasn1-6/now 4.21.0-2 arm64 [installed,local]
libteckit0/now 2.5.13+ds-1 arm64 [installed,local]
libtexlua53-5/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libtext-charwidth-perl/now 0.04-11build4 arm64 [installed,local]
libtext-wrapi18n-perl/now 0.06-10 all [installed,local]
libtinfo6/now 6.6+20251231-1 arm64 [installed,local]
libudev1/now 259.9-0ubuntu0.1 arm64 [installed,local]
libunistring5/now 1.3-2build1 arm64 [installed,local]
libuuid1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libx11-6/now 2:1.8.13-1ubuntu0.1 arm64 [installed,local]
libx11-data/now 2:1.8.13-1ubuntu0.1 all [installed,local]
libxau6/now 1:1.0.11-1build2 arm64 [installed,local]
libxaw7/now 2:1.0.16-1build1 arm64 [installed,local]
libxcb-render0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-shm0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb1/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxdmcp6/now 1:1.1.5-2 arm64 [installed,local]
libxext6/now 2:1.3.4-1build3 arm64 [installed,local]
libxi6/now 2:1.8.2-2 arm64 [installed,local]
libxmu6/now 2:1.1.3-4 arm64 [installed,local]
libxpm4/now 1:3.5.17-1ubuntu0.26.04.2 arm64 [installed,local]
libxrender1/now 1:0.9.12-1build1 arm64 [installed,local]
libxt6t64/now 1:1.2.1-1.3build1 arm64 [installed,local]
libxxhash0/now 0.8.3-2build1 arm64 [installed,local]
libyaml-0-2/now 0.2.5-2build3 arm64 [installed,local]
libzstd1/now 1.5.7+dfsg-3 arm64 [installed,local]
libzzip-0-13t64/now 0.13.78+dfsg.1-0.2 arm64 [installed,local]
locales/now 2.43-2ubuntu2.4 all [installed,local]
login.defs/now 1:4.17.4-2ubuntu3 all [installed,local]
login/now 1:4.16.0-2+really2.41.3-3ubuntu2.2 arm64 [installed,local]
logsave/now 1.47.2-3ubuntu4 arm64 [installed,local]
mawk/now 1.3.4.20260129-1 arm64 [installed,local]
media-types/now 14.0.0build1 all [installed,local]
mount/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
nano-tiny/now 8.7.1-1ubuntu0.1 arm64 [installed,local]
ncurses-base/now 6.6+20251231-1 all [installed,local]
ncurses-bin/now 6.6+20251231-1 arm64 [installed,local]
netbase/now 6.5build1 all [installed,local]
openssh-client/now 1:10.2p1-2ubuntu3.8 arm64 [installed,local]
openssl-provider-legacy/now 3.5.5-1ubuntu3.7 arm64 [installed,local]
openssl/now 3.5.5-1ubuntu3.7 arm64 [installed,local]
pandoc-data/now 3.7.0.2-1build1 all [installed,local]
pandoc/now 3.7.0.2+ds-1 arm64 [installed,local]
passwd/now 1:4.17.4-2ubuntu3 arm64 [installed,local]
perl-base/now 5.40.1-7ubuntu0.3 arm64 [installed,local]
perl-modules-5.40/now 5.40.1-7ubuntu0.3 all [installed,local]
perl/now 5.40.1-7ubuntu0.3 arm64 [installed,local]
preview-latex-style/now 13.2-1.1 all [installed,local]
procps/now 2:4.0.4-9ubuntu1 arm64 [installed,local]
python3-minimal/now 3.14.3-0ubuntu2 arm64 [installed,local]
python3.14-minimal/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
python3.14/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
python3/now 3.14.3-0ubuntu2 arm64 [installed,local]
readline-common/now 8.3-4 all [installed,local]
run-one/now 1.17-0ubuntu3 all [installed,local]
rust-coreutils/now 0.10.0-1ubuntu2~26.04.1 arm64 [installed,local]
sed/now 4.9-2ubuntu1 arm64 [installed,local]
sensible-utils/now 0.0.26build1 all [installed,local]
sudo-common/now 1.2ubuntu all [installed,local]
sudo/now 1.9.17p2-1ubuntu3.2 arm64 [installed,local]
sysvinit-utils/now 3.15-5ubuntu1 arm64 [installed,local]
t1utils/now 1.41-4build4 arm64 [installed,local]
tar/now 1.35+dfsg-4ubuntu0.4 arm64 [installed,local]
teckit/now 2.5.13+ds-1 arm64 [installed,local]
tex-common/now 6.20 all [installed,local]
texlive-base/now 2025.20260124-1 all [installed,local]
texlive-binaries/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
texlive-fonts-recommended/now 2025.20260124-1 all [installed,local]
texlive-latex-base/now 2025.20260124-1 all [installed,local]
texlive-latex-extra/now 2025.20260124-1 all [installed,local]
texlive-latex-recommended/now 2025.20260124-1 all [installed,local]
texlive-pictures/now 2025.20260124-1 all [installed,local]
texlive-plain-generic/now 2025.20260124-1 all [installed,local]
texlive-xetex/now 2025.20260124-1 all [installed,local]
tini/now 0.19.0-6 arm64 [installed,local]
tipa/now 2:1.3-21build1 all [installed,local]
tzdata/now 2026e-0ubuntu0.26.04.1 all [installed,local]
ubuntu-keyring/now 2023.11.28.1build1 all [installed,local]
ucf/now 3.0052ubuntu1 all [installed,local]
unzip/now 6.0-29ubuntu1 arm64 [installed,local]
util-linux/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
vim-common/now 2:9.1.2141-1ubuntu4.10 all [installed,local]
vim-tiny/now 2:9.1.2141-1ubuntu4.10 arm64 [installed,local]
wget/now 1.25.0-2ubuntu4.4 arm64 [installed,local]
x11-common/now 1:7.7+26ubuntu1 all [installed,local]
xclip/now 0.13-4build1 arm64 [installed,local]
xdg-utils/now 1.2.1-2ubuntu2 all [installed,local]
zlib1g/now 1:1.3.dfsg+really1.3.1-1ubuntu3.2 arm64 [installed,local]
```

## Julia Packages

`julia -E 'using InteractiveUtils; versioninfo()'`:

```text
Julia Version 1.13.3
Commit 67ac47b9cd8 (2026-10-25 15:28 UTC)
Build Info:
  Official https://julialang.org release
Platform Info:
  OS: Linux (aarch64-linux-gnu)
  CPU: 4 × unknown
  WORD_SIZE: 64
  LLVM: libLLVM-20.1.8 (ORCJIT, neoverse-n2)
  GC: Built with stock GC
Threads: 1 default, 1 interactive, 1 GC (on 4 virtual cores)
Environment:
  JULIA_DEPOT_PATH = /opt/julia
  JULIA_PKGDIR = /opt/julia
nothing
```

`julia -E 'import Pkg; Pkg.status()'`:

```text
Status `/opt/julia/environments/v1.13/Project.toml`
  [f67ccb44] HDF5 v0.17.4
  [7073ff75] IJulia v1.34.4
  [c3e4b0f8] Pluto v1.1.0
nothing
```
