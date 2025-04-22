# Build manifest for image: docker-stacks-foundation:7e7dfd53f987

## Build Info

- Build timestamp: 2025-04-22T23:12:51Z
- Docker image: `quay.io/mathbunnyru/docker-stacks-foundation:7e7dfd53f987`
- Docker image size: 394MB
- Git commit SHA: [7e7dfd53f9870482d5b81e0ed779e5aa5c07892f](https://github.com/mathbunnyru/docker-stacks/commit/7e7dfd53f9870482d5b81e0ed779e5aa5c07892f)
- Git commit message:

```text
Bump stefanzweifel/git-auto-commit-action from 5.1.0 to 5.2.0 (#2287)

Bumps [stefanzweifel/git-auto-commit-action](https://github.com/stefanzweifel/git-auto-commit-action) from 5.1.0 to 5.2.0.
- [Release notes](https://github.com/stefanzweifel/git-auto-commit-action/releases)
- [Changelog](https://github.com/stefanzweifel/git-auto-commit-action/blob/master/CHANGELOG.md)
- [Commits](https://github.com/stefanzweifel/git-auto-commit-action/compare/e348103e9026cc0eee72ae06630dbe30c8bf7a79...b863ae1933cb653a53c021fe36dbb774e1fb9403)

---
updated-dependencies:
- dependency-name: stefanzweifel/git-auto-commit-action
  dependency-version: 5.2.0
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
```

## Python Packages

Python 3.12.10

`conda info`:

```text
     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 25.3.1
    conda-build version : not installed
         python version : 3.12.10.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=neoverse_n2
                          __conda=25.3.1=0
                          __glibc=2.39=0
                          __linux=6.8.0=0
                          __unix=0=0
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-aarch64
                          https://conda.anaconda.org/conda-forge/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
               platform : linux-aarch64
             user-agent : conda/25.3.1 requests/2.32.3 CPython/3.12.10 Linux/6.8.0-1021-azure ubuntu/24.04.2 glibc/2.39 solver/libmamba conda-libmamba-solver/25.3.0 libmambapy/2.1.0
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

`mamba info`:

```text
       libmamba version : 2.1.0
          mamba version : 2.1.0
           curl version : libcurl/8.13.0 OpenSSL/3.5.0 zlib/1.3.1 zstd/1.5.7 libssh2/1.11.1 nghttp2/1.64.0
     libarchive version : libarchive 3.7.7 zlib/1.3.1 liblzma/5.8.1 bz2lib/1.0.8 liblz4/1.10.0 libzstd/1.5.7
       envs directories : /opt/conda/envs
          package cache : /opt/conda/pkgs
                          /home/jovyan/.mamba/pkgs
            environment : base
           env location : /opt/conda
      user config files : /home/jovyan/.mambarc
 populated config files : /opt/conda/.condarc
       virtual packages : __unix=0=0
                          __linux=6.8.0=0
                          __glibc=2.39=0
                          __archspec=1=aarch64
               channels : https://conda.anaconda.org/conda-forge/linux-aarch64
                          https://conda.anaconda.org/conda-forge/noarch
       base environment : /opt/conda
               platform : linux-aarch64
```

`mamba list`:

```text
List of packages in environment: "/opt/conda"

  Name                     Version       Build               Channel
──────────────────────────────────────────────────────────────────────────
  _openmp_mutex            4.5           2_gnu               conda-forge
  archspec                 0.2.5         pyhd8ed1ab_0        conda-forge
  boltons                  24.0.0        pyhd8ed1ab_1        conda-forge
  brotli-python            1.1.0         py312h6f74592_2     conda-forge
  bzip2                    1.0.8         h68df207_7          conda-forge
  c-ares                   1.34.5        h86ecc28_0          conda-forge
  ca-certificates          2025.1.31     hbd8a1cb_1          conda-forge
  certifi                  2025.1.31     pyhd8ed1ab_0        conda-forge
  cffi                     1.17.1        py312hac81daf_0     conda-forge
  charset-normalizer       3.4.1         pyhd8ed1ab_0        conda-forge
  colorama                 0.4.6         pyhd8ed1ab_1        conda-forge
  conda                    25.3.1        py312h996f985_1     conda-forge
  conda-libmamba-solver    25.3.0        pyhd8ed1ab_0        conda-forge
  conda-package-handling   2.4.0         pyh7900ff3_2        conda-forge
  conda-package-streaming  0.11.0        pyhd8ed1ab_1        conda-forge
  cpp-expected             1.1.0         h17cf362_1          conda-forge
  distro                   1.9.0         pyhd8ed1ab_1        conda-forge
  fmt                      11.1.4        h97e1849_1          conda-forge
  frozendict               2.4.6         py312hb2c0f52_0     conda-forge
  h2                       4.2.0         pyhd8ed1ab_0        conda-forge
  hpack                    4.1.0         pyhd8ed1ab_0        conda-forge
  hyperframe               6.1.0         pyhd8ed1ab_0        conda-forge
  icu                      75.1          hf9b3779_0          conda-forge
  idna                     3.10          pyhd8ed1ab_1        conda-forge
  jsonpatch                1.33          pyhd8ed1ab_1        conda-forge
  jsonpointer              3.0.0         py312h996f985_1     conda-forge
  jupyter_core             5.7.2         pyh31011fe_1        conda-forge
  keyutils                 1.6.1         h4e544f5_0          conda-forge
  krb5                     1.21.3        h50a48e9_0          conda-forge
  ld_impl_linux-aarch64    2.43          h80caac9_4          conda-forge
  libarchive               3.7.7         h91b5310_4          conda-forge
  libcurl                  8.13.0        h6702fde_0          conda-forge
  libedit                  3.1.20250104  pl5321h976ea20_0    conda-forge
  libev                    4.33          h31becfc_2          conda-forge
  libexpat                 2.7.0         h5ad3122_0          conda-forge
  libffi                   3.4.6         he21f813_1          conda-forge
  libgcc                   14.2.0        he277a41_2          conda-forge
  libgcc-ng                14.2.0        he9431aa_2          conda-forge
  libgomp                  14.2.0        he277a41_2          conda-forge
  libiconv                 1.18          hc99b53d_1          conda-forge
  liblzma                  5.8.1         h86ecc28_0          conda-forge
  libmamba                 2.1.0         hbe5a9cd_0          conda-forge
  libmambapy               2.1.0         py312h033ebb1_0     conda-forge
  libnghttp2               1.64.0        hc8609a4_0          conda-forge
  libnsl                   2.0.1         h31becfc_0          conda-forge
  libsolv                  0.7.30        h62756fc_0          conda-forge
  libsqlite                3.49.1        h5eb1b54_2          conda-forge
  libssh2                  1.11.1        ha41c0db_0          conda-forge
  libstdcxx                14.2.0        h3f4de04_2          conda-forge
  libstdcxx-ng             14.2.0        hf1166c9_2          conda-forge
  libuuid                  2.38.1        hb4cce97_0          conda-forge
  libxcrypt                4.4.36        h31becfc_1          conda-forge
  libxml2                  2.13.7        he060846_1          conda-forge
  libzlib                  1.3.1         h86ecc28_2          conda-forge
  lz4-c                    1.10.0        h5ad3122_1          conda-forge
  lzo                      2.10          h31becfc_1001       conda-forge
  mamba                    2.1.0         hf3e92e0_0          conda-forge
  menuinst                 2.2.0         py312h996f985_0     conda-forge
  ncurses                  6.5           ha32ae93_3          conda-forge
  nlohmann_json            3.11.3        h0a1ffab_1          conda-forge
  openssl                  3.5.0         hd08dc88_0          conda-forge
  packaging                25.0          pyh29332c3_1        conda-forge
  pip                      25.0.1        pyh8b19718_0        conda-forge
  platformdirs             4.3.7         pyh29332c3_0        conda-forge
  pluggy                   1.5.0         pyhd8ed1ab_1        conda-forge
  pybind11-abi             4             hd8ed1ab_3          conda-forge
  pycosat                  0.6.6         py312hb2c0f52_2     conda-forge
  pycparser                2.22          pyh29332c3_1        conda-forge
  pysocks                  1.7.1         pyha55dd90_7        conda-forge
  python                   3.12.10       h1683364_0_cpython  conda-forge
  python_abi               3.12          7_cp312             conda-forge
  readline                 8.2           h8382b9d_2          conda-forge
  reproc                   14.2.5.post0  h86ecc28_0          conda-forge
  reproc-cpp               14.2.5.post0  h5ad3122_0          conda-forge
  requests                 2.32.3        pyhd8ed1ab_1        conda-forge
  ruamel.yaml              0.18.10       py312hb2c0f52_0     conda-forge
  ruamel.yaml.clib         0.2.8         py312hb2c0f52_1     conda-forge
  setuptools               79.0.0        pyhff2d567_0        conda-forge
  simdjson                 3.12.3        h17cf362_0          conda-forge
  spdlog                   1.15.2        h7344f28_0          conda-forge
  tk                       8.6.13        h194ca79_0          conda-forge
  tqdm                     4.67.1        pyhd8ed1ab_1        conda-forge
  traitlets                5.14.3        pyhd8ed1ab_1        conda-forge
  truststore               0.10.1        pyh29332c3_0        conda-forge
  tzdata                   2025b         h78e105d_0          conda-forge
  urllib3                  2.4.0         pyhd8ed1ab_0        conda-forge
  wheel                    0.45.1        pyhd8ed1ab_1        conda-forge
  yaml-cpp                 0.8.0         h5ad3122_0          conda-forge
  zstandard                0.23.0        py312hb2c0f52_1     conda-forge
  zstd                     1.5.7         hbcf94c1_2          conda-forge
```

## Apt Packages

`apt list --installed`:

```text
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
apt/now 2.7.14build2 arm64 [installed,local]
base-files/now 13ubuntu10.2 arm64 [installed,local]
base-passwd/now 3.6.3build1 arm64 [installed,local]
bash/now 5.2.21-2ubuntu4 arm64 [installed,local]
bsdutils/now 1:2.39.3-9ubuntu6.2 arm64 [installed,local]
bzip2/now 1.0.8-5.1build0.1 arm64 [installed,local]
ca-certificates/now 20240203 all [installed,local]
coreutils/now 9.4-3ubuntu6 arm64 [installed,local]
dash/now 0.5.12-6ubuntu5 arm64 [installed,local]
debconf/now 1.5.86ubuntu1 all [installed,local]
debianutils/now 5.17build1 arm64 [installed,local]
diffutils/now 1:3.10-1build1 arm64 [installed,local]
dpkg/now 1.22.6ubuntu6.1 arm64 [installed,local]
e2fsprogs/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
findutils/now 4.9.0-5build1 arm64 [installed,local]
gcc-14-base/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
gpgv/now 2.4.4-2ubuntu17.2 arm64 [installed,local]
grep/now 3.11-4build1 arm64 [installed,local]
gzip/now 1.12-1ubuntu3 arm64 [installed,local]
hostname/now 3.23+nmu2ubuntu2 arm64 [installed,local]
init-system-helpers/now 1.66ubuntu1 all [installed,local]
libacl1/now 2.3.2-1build1.1 arm64 [installed,local]
libapparmor1/now 4.0.1really4.0.1-0ubuntu0.24.04.3 arm64 [installed,local]
libapt-pkg6.0t64/now 2.7.14build2 arm64 [installed,local]
libassuan0/now 2.5.6-1build1 arm64 [installed,local]
libattr1/now 1:2.5.2-1build1.1 arm64 [installed,local]
libaudit-common/now 1:3.1.2-2.1build1.1 all [installed,local]
libaudit1/now 1:3.1.2-2.1build1.1 arm64 [installed,local]
libblkid1/now 2.39.3-9ubuntu6.2 arm64 [installed,local]
libbz2-1.0/now 1.0.8-5.1build0.1 arm64 [installed,local]
libc-bin/now 2.39-0ubuntu8.4 arm64 [installed,local]
libc6/now 2.39-0ubuntu8.4 arm64 [installed,local]
libcap-ng0/now 0.8.4-2build2 arm64 [installed,local]
libcap2/now 1:2.66-5ubuntu2.2 arm64 [installed,local]
libcom-err2/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
libcrypt1/now 1:4.4.36-4build1 arm64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-7 arm64 [installed,local]
libdebconfclient0/now 0.271ubuntu3 arm64 [installed,local]
libext2fs2t64/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
libffi8/now 3.4.6-1build1 arm64 [installed,local]
libgcc-s1/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libgcrypt20/now 1.10.3-2build1 arm64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-2ubuntu6.1 arm64 [installed,local]
libgnutls30t64/now 3.8.3-1.1ubuntu3.3 arm64 [installed,local]
libgpg-error0/now 1.47-3build2.1 arm64 [installed,local]
libhogweed6t64/now 3.9.1-2.2build1.1 arm64 [installed,local]
libidn2-0/now 2.3.7-2build1.1 arm64 [installed,local]
liblz4-1/now 1.9.4-1build1.1 arm64 [installed,local]
liblzma5/now 5.6.1+really5.4.5-1ubuntu0.2 arm64 [installed,local]
libmd0/now 1.1.0-2build1.1 arm64 [installed,local]
libmount1/now 2.39.3-9ubuntu6.2 arm64 [installed,local]
libncursesw6/now 6.4+20240113-1ubuntu2 arm64 [installed,local]
libnettle8t64/now 3.9.1-2.2build1.1 arm64 [installed,local]
libnpth0t64/now 1.6-3.1build1 arm64 [installed,local]
libp11-kit0/now 0.25.3-4ubuntu2.1 arm64 [installed,local]
libpam-modules-bin/now 1.5.3-5ubuntu5.1 arm64 [installed,local]
libpam-modules/now 1.5.3-5ubuntu5.1 arm64 [installed,local]
libpam-runtime/now 1.5.3-5ubuntu5.1 all [installed,local]
libpam0g/now 1.5.3-5ubuntu5.1 arm64 [installed,local]
libpcre2-8-0/now 10.42-4ubuntu2.1 arm64 [installed,local]
libproc2-0/now 2:4.0.4-4ubuntu3.2 arm64 [installed,local]
libpsl5t64/now 0.21.2-1.1build1 arm64 [installed,local]
libseccomp2/now 2.5.5-1ubuntu3.1 arm64 [installed,local]
libselinux1/now 3.5-2ubuntu2.1 arm64 [installed,local]
libsemanage-common/now 3.5-1build5 all [installed,local]
libsemanage2/now 3.5-1build5 arm64 [installed,local]
libsepol2/now 3.5-2build1 arm64 [installed,local]
libsmartcols1/now 2.39.3-9ubuntu6.2 arm64 [installed,local]
libss2/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
libssl3t64/now 3.0.13-0ubuntu3.5 arm64 [installed,local]
libstdc++6/now 14.2.0-4ubuntu2~24.04 arm64 [installed,local]
libsystemd0/now 255.4-1ubuntu8.6 arm64 [installed,local]
libtasn1-6/now 4.19.0-3ubuntu0.24.04.1 arm64 [installed,local]
libtinfo6/now 6.4+20240113-1ubuntu2 arm64 [installed,local]
libudev1/now 255.4-1ubuntu8.6 arm64 [installed,local]
libunistring5/now 1.1-2build1.1 arm64 [installed,local]
libuuid1/now 2.39.3-9ubuntu6.2 arm64 [installed,local]
libxxhash0/now 0.8.2-2build1 arm64 [installed,local]
libzstd1/now 1.5.5+dfsg2-2build1.1 arm64 [installed,local]
locales/now 2.39-0ubuntu8.4 all [installed,local]
login/now 1:4.13+dfsg1-4ubuntu3.2 arm64 [installed,local]
logsave/now 1.47.0-2.4~exp1ubuntu4.1 arm64 [installed,local]
mawk/now 1.3.4.20240123-1build1 arm64 [installed,local]
mount/now 2.39.3-9ubuntu6.2 arm64 [installed,local]
ncurses-base/now 6.4+20240113-1ubuntu2 all [installed,local]
ncurses-bin/now 6.4+20240113-1ubuntu2 arm64 [installed,local]
netbase/now 6.4 all [installed,local]
openssl/now 3.0.13-0ubuntu3.5 arm64 [installed,local]
passwd/now 1:4.13+dfsg1-4ubuntu3.2 arm64 [installed,local]
perl-base/now 5.38.2-3.2ubuntu0.1 arm64 [installed,local]
procps/now 2:4.0.4-4ubuntu3.2 arm64 [installed,local]
sed/now 4.9-2build1 arm64 [installed,local]
sensible-utils/now 0.0.22 all [installed,local]
sudo/now 1.9.15p5-3ubuntu5 arm64 [installed,local]
sysvinit-utils/now 3.08-6ubuntu3 arm64 [installed,local]
tar/now 1.35+dfsg-3build1 arm64 [installed,local]
tini/now 0.19.0-1 arm64 [installed,local]
ubuntu-keyring/now 2023.11.28.1 all [installed,local]
unminimize/now 0.2.1 arm64 [installed,local]
util-linux/now 2.39.3-9ubuntu6.2 arm64 [installed,local]
wget/now 1.21.4-1ubuntu4.1 arm64 [installed,local]
zlib1g/now 1:1.3.dfsg-3.1ubuntu2.1 arm64 [installed,local]
```
