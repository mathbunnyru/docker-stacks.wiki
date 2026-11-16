# Build manifest for image: tensorflow-notebook:660dc22b671e

## Build Info

- Build timestamp: 2026-11-16T10:59:17Z
- Docker image: `quay.io/mathbunnyru/tensorflow-notebook:660dc22b671e`
- Docker image size: 14.8GB
- Git commit SHA: [660dc22b671e02e765273c9f8931588b4a00f263](https://github.com/mathbunnyru/docker-stacks/commit/660dc22b671e02e765273c9f8931588b4a00f263)
- Git commit message:

```text
Replace Spark's bundled Netty to fix CVE-2026-75595 (#2617)

* Replace Spark's bundled Netty to fix CVE-2026-75595

Spark 4.2.0 bundles Netty 4.2.13.Final, affected by CVE-2026-75595
(GHSA-c4c3-7fpv-j4q5, SNI routing bypass), fixed in 4.2.17.Final. Like the
Derby jar, replace the bundled Netty jars with the fixed release from Maven
Central, checked against its sha256, and fail the build once Spark bumps the
bundled version. Remove jars/connect-repl, a Scala REPL fat jar with the same
Netty shaded in that PySpark never loads.

* Also remove the YARN shuffle service jar, which shades Netty

trivy finds Netty 4.2.13.Final shaded inside yarn/spark-4.2.0-yarn-shuffle.jar,
the YARN external shuffle service, a plugin for Hadoop YARN NodeManagers that a
notebook never loads.

* Update replacement Netty to 4.2.20.Final

* Replace Spark's Netty in the installation layer

Deleting the bundled Netty jars, jars/connect-repl and yarn/ in a later layer doesn't remove them from the image,
so the replacement only added size.
Doing it in the same RUN as the installation keeps them out of the image.

* Test that Spark runs on a single, working Netty version

* Update netty-tcnative to the release Netty 4.2.20.Final is built against

Spark bundles netty-tcnative 2.0.76.Final, while Netty 4.2.20.Final depends on 2.0.85.Final,
the same pair upstream Spark moved to in SPARK-60996.

* Check Spark's Netty at runtime in a container test

Unit tests run with no_warnings=True, but starting a Spark session emits the expected jdk.incubator.vector warning.
The runtime checks move to test_spark.py, which allows exactly that warning, as test_spark_shell does.

* Allow unset Spark build args in the installation layer

spark_version and scala_version are unset by default, so set -u fails the build.

---------

Co-authored-by: jamesbeedy <jamesbeedy@gmail.com>
```

## Python Packages

Python 3.13.18

`conda info`:

```text
     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 26.10.0
    conda-build version : not installed
         python version : 3.13.18.final.0
                 solver : rattler (default)
       virtual packages : __archspec=1=neoverse_n2
                          __conda=26.10.0=0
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
             user-agent : conda/26.10.0 requests/2.34.2 CPython/3.13.18 Linux/7.0.0-1019-azure ubuntu/26.04.1 glibc/2.43 solver/rattler conda-rattler-solver/26.11.0 py-rattler/0.28.1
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

  Name                              Version       Build                    Channel
────────────────────────────────────────────────────────────────────────────────────────
  _openmp_mutex                     4.5           20_gnu                   conda-forge
  _python_abi3_support              1.0           hd8ed1ab_3               conda-forge
  absl-py                           2.5.1         pypi_0                   pypi
  aiodns                            4.0.4         pyhcf101f3_0             conda-forge
  aiohappyeyeballs                  2.7.1         pyhd8ed1ab_0             conda-forge
  aiohttp                           3.14.5        py313hd50f550_1          conda-forge
  aiosignal                         1.4.0         pyhd8ed1ab_0             conda-forge
  alembic                           1.20.1        pyh5ded981_0             conda-forge
  altair                            6.3.0         pyh5ded981_0             conda-forge
  annotated-types                   0.8.0         pyhd8ed1ab_0             conda-forge
  anyio                             4.16.0        pyh5ded981_1             conda-forge
  archspec                          0.2.6         pyhd8ed1ab_0             conda-forge
  argon2-cffi                       25.1.0        pyhd8ed1ab_0             conda-forge
  argon2-cffi-bindings              26.1.0        py313hc935821_2          conda-forge
  arrow                             1.4.0         pyhcf101f3_0             conda-forge
  asttokens                         3.0.2         pyhd8ed1ab_0             conda-forge
  astunparse                        1.6.3         pypi_0                   pypi
  async-lru                         2.4.0         pyh5ded981_0             conda-forge
  attrs                             26.1.0        pyhcf101f3_0             conda-forge
  aws-c-auth                        0.8.1         hb7ec8d5_0               conda-forge
  aws-c-cal                         0.8.1         h740c5af_3               conda-forge
  aws-c-common                      0.10.6        h86ecc28_0               conda-forge
  aws-c-compression                 0.3.0         h0f0193d_5               conda-forge
  aws-c-event-stream                0.5.0         hcbd8f92_11              conda-forge
  aws-c-http                        0.9.2         h3df160d_4               conda-forge
  aws-c-io                          0.15.3        hfd5ba81_6               conda-forge
  aws-c-mqtt                        0.11.0        h5f50e26_12              conda-forge
  aws-c-s3                          0.7.9         h05b070f_1               conda-forge
  aws-c-sdkutils                    0.2.2         h0f0193d_0               conda-forge
  aws-checksums                     0.2.2         h0f0193d_4               conda-forge
  aws-crt-cpp                       0.29.9        hab3ce66_2               conda-forge
  aws-sdk-cpp                       1.11.489      h88461e4_0               conda-forge
  azure-core-cpp                    1.16.4        h195d8e7_1               conda-forge
  azure-identity-cpp                1.13.3        h67fe8a2_3               conda-forge
  azure-storage-blobs-cpp           12.19.0       h3dec612_0               conda-forge
  azure-storage-common-cpp          12.15.0       hf76b329_0               conda-forge
  azure-storage-files-datalake-cpp  12.17.0       h051f6bf_0               conda-forge
  babel                             2.18.0        pyhcf101f3_1             conda-forge
  backports.zstd                    1.8.0         py313hce7e084_1          conda-forge
  beautifulsoup4                    4.15.0        pyha770c72_0             conda-forge
  blas                              2.312         openblas                 conda-forge
  blas-devel                        3.11.0        12_h9678261_openblas     conda-forge
  bleach                            6.4.0         pyhcf101f3_0             conda-forge
  bleach-with-css                   6.4.0         hac0b51c_0               conda-forge
  blinker                           1.9.0         pyhff2d567_0             conda-forge
  blosc                             1.21.7        h550a504_0               conda-forge
  bokeh                             2.4.3         pyhd8ed1ab_3             conda-forge
  boltons                           26.2.0        pyhd8ed1ab_0             conda-forge
  bottleneck                        1.6.1         np2py313h8ca85bb_0       conda-forge
  brotli                            1.1.1         h52fc18c_0               conda-forge
  brotli-bin                        1.1.1         hdc3483e_0               conda-forge
  bzip2                             1.0.8         h4777abc_10              conda-forge
  c-ares                            1.34.9        h29ee22c_0               conda-forge
  c-blosc2                          3.6.1         h84c80c1_0               conda-forge
  ca-certificates                   2026.10.23    hbd8a1cb_0               conda-forge
  cached-property                   2.0.1         pyhcf101f3_0             conda-forge
  cached_property                   2.0.1         pyhcf101f3_0             conda-forge
  cairo                             1.18.6        hca320e2_0               conda-forge
  certifi                           2026.10.23    pyhd8ed1ab_3             conda-forge
  certipy                           0.2.3         pyhcf101f3_0             conda-forge
  cffi                              2.1.1         py313h17ab224_4          conda-forge
  charset-normalizer                3.5.1         pyhd8ed1ab_0             conda-forge
  click                             8.5.1         pyh5ded981_0             conda-forge
  cloudpickle                       3.1.2         pyhcf101f3_1             conda-forge
  colorama                          0.4.6         pyhd8ed1ab_1             conda-forge
  comm                              0.2.3         pyhe01879c_0             conda-forge
  conda                             26.10.0       py313h3193a41_1          conda-forge
  conda-index                       0.13.0        pyh5ded981_0             conda-forge
  conda-libmamba-solver             26.10.1       pyh5ded981_0             conda-forge
  conda-lockfiles                   0.2.2         pyhd8ed1ab_0             conda-forge
  conda-package-handling            2.6.0         pyh5ded981_0             conda-forge
  conda-package-streaming           0.13.0        pyhd8ed1ab_0             conda-forge
  conda-pycosat-solver              26.10.0       pyh5ded981_0             conda-forge
  conda-pypi                        0.13.0        pyh5ded981_1             conda-forge
  conda-rattler-solver              26.11.0       pyh5ded981_0             conda-forge
  conda-self                        0.3.0         pyhd8ed1ab_0             conda-forge
  contourpy                         1.4.0         py313hd336b04_1          conda-forge
  cpp-expected                      1.3.1         hdc560ac_1               conda-forge
  cpython                           3.13.18       py313hd8ed1ab_100        conda-forge
  cryptography                      50.0.2        py311h9269228_1          conda-forge
  cycler                            0.12.1        pyhcf101f3_2             conda-forge
  cython                            3.3.1         py313h7f966aa_1          conda-forge
  cytoolz                           1.2.0         py313he745173_0          conda-forge
  dask                              2023.3.0      pyhd8ed1ab_0             conda-forge
  dask-core                         2023.3.0      pyhd8ed1ab_0             conda-forge
  debugpy                           1.8.22        py313h6aaf4cc_1          conda-forge
  defusedxml                        0.7.1         pyhd8ed1ab_0             conda-forge
  dill                              0.4.1         pyhcf101f3_0             conda-forge
  distributed                       2023.3.0      pyhd8ed1ab_0             conda-forge
  distro                            1.9.0         pyhd8ed1ab_1             conda-forge
  et_xmlfile                        2.0.0         pyhd8ed1ab_1             conda-forge
  executing                         2.3.0         pyhd8ed1ab_0             conda-forge
  flatbuffers                       25.12.19      pypi_0                   pypi
  fmt                               12.1.0        h166da81_1               conda-forge
  font-ttf-dejavu-sans-mono         2.37          hab24e00_0               conda-forge
  font-ttf-inconsolata              3.000         h77eed37_0               conda-forge
  font-ttf-source-code-pro          2.038         h77eed37_0               conda-forge
  font-ttf-ubuntu                   0.83          h77eed37_4               conda-forge
  fontconfig                        2.18.3        ha4b22b4_2               conda-forge
  fonts-conda-ecosystem             1             0                        conda-forge
  fonts-conda-forge                 1             hc364b38_1               conda-forge
  fonttools                         4.68.0        py313h024482b_0          conda-forge
  formulaic                         1.2.2         pyhd8ed1ab_0             conda-forge
  fqdn                              1.6.0         pyh5ded981_0             conda-forge
  freetype                          2.14.3        h8af1aa0_2               conda-forge
  fribidi                           1.0.18        h5bc82ec_0               conda-forge
  frozendict                        2.5.0         pyhb5810a6_0             conda-forge
  frozenlist                        1.8.0         py313h7da989e_1          conda-forge
  fsspec                            2026.9.0      pyhd8ed1ab_0             conda-forge
  gast                              0.7.0         pypi_0                   pypi
  gflags                            2.2.2         h5ad3122_1005            conda-forge
  gitdb                             4.0.12        pyhd8ed1ab_0             conda-forge
  gitpython                         3.2.1         pyh5ded981_0             conda-forge
  glog                              0.7.1         h468a4a4_0               conda-forge
  gmp                               6.3.0         h4d6b352_3               conda-forge
  gmpy2                             2.3.2         py313h0eb9e51_0          conda-forge
  google-pasta                      0.2.0         pypi_0                   pypi
  graphite2                         1.3.15        h7ac5ae9_1               conda-forge
  grpcio                            1.85.1        pypi_0                   pypi
  h11                               0.16.0        pyhcf101f3_1             conda-forge
  h2                                4.4.1         pyhcf101f3_0             conda-forge
  h5py                              3.16.0        nompi_py313ha747cd2_105  conda-forge
  hdf5                              1.14.6        nompi_hf95b8e7_110       conda-forge
  hpack                             4.2.0         pyhd8ed1ab_0             conda-forge
  httpcore                          1.0.9         pyh29332c3_0             conda-forge
  httpcore2                         2.16.0        pyh5ded981_0             conda-forge
  httpx                             0.28.1        pyhd8ed1ab_0             conda-forge
  httpx2                            2.16.0        pyh4fe4dc5_0             conda-forge
  hyperframe                        6.1.0         pyhd8ed1ab_0             conda-forge
  icu                               78.3          py311h3512406_2          conda-forge
  idna                              3.20          pyh5ded981_0             conda-forge
  imageio                           2.38.1        pyh5ded981_0             conda-forge
  importlib-metadata                10.0.0        pyh5ded981_0             conda-forge
  interface_meta                    1.3.0         pyhd8ed1ab_1             conda-forge
  ipykernel                         7.4.0         pyh4a3486f_0             conda-forge
  ipympl                            0.10.0        pyhcf101f3_0             conda-forge
  ipython                           9.18.1        pyh53cf698_0             conda-forge
  ipython_genutils                  0.2.0         pyhd8ed1ab_2             conda-forge
  ipython_pygments_lexers           1.1.1         pyhd8ed1ab_0             conda-forge
  ipywidgets                        8.1.9         pyhd8ed1ab_0             conda-forge
  isoduration                       20.11.0       pyhd8ed1ab_1             conda-forge
  jedi                              0.20.1        pyh5ded981_0             conda-forge
  jinja2                            3.1.6         pyhcf101f3_1             conda-forge
  joblib                            1.6.0         pyhcf101f3_0             conda-forge
  json5                             0.17.3        pyhd8ed1ab_0             conda-forge
  jsonpointer                       3.12          pyh5ded981_0             conda-forge
  jsonschema                        4.26.0        pyhcf101f3_1             conda-forge
  jsonschema-specifications         2025.9.1      pyhcf101f3_0             conda-forge
  jsonschema-with-format-nongpl     4.26.0        hcf101f3_1               conda-forge
  jupyter-builder                   1.3.0         pyh5ded981_0             conda-forge
  jupyter-lsp                       2.3.1         pyhcf101f3_0             conda-forge
  jupyter-server-proxy              4.6.1         pyh5ded981_0             conda-forge
  jupyter_client                    8.10.0        pyhcf101f3_0             conda-forge
  jupyter_core                      5.9.1         pyhc90fa1f_0             conda-forge
  jupyter_events                    0.12.1        pyhcf101f3_0             conda-forge
  jupyter_server                    2.21.1        pyh5ded981_0             conda-forge
  jupyter_server_terminals          0.5.4         pyhcf101f3_0             conda-forge
  jupyterhub-base                   6.2.0         pyh53cf698_0             conda-forge
  jupyterhub-singleuser             6.2.0         h5f2117e_0               conda-forge
  jupyterlab                        4.6.6         pyhd8ed1ab_0             conda-forge
  jupyterlab-git                    0.55.0        pyh8644b8f_0             conda-forge
  jupyterlab-git-core               0.55.0        pyh5ded981_0             conda-forge
  jupyterlab_pygments               0.3.0         pyhd8ed1ab_2             conda-forge
  jupyterlab_server                 2.28.1        pyh5ded981_0             conda-forge
  jupyterlab_widgets                3.0.17        pyhcf101f3_0             conda-forge
  keras                             3.15.1        pypi_0                   pypi
  keyutils                          1.6.3         h5bc82ec_1               conda-forge
  kiwisolver                        1.5.1         py313hd336b04_4          conda-forge
  krb5                              1.22.2        h095d8e5_2               conda-forge
  lark                              1.3.1         pyhd8ed1ab_0             conda-forge
  lazy-loader                       0.6           pyhd8ed1ab_0             conda-forge
  lcms2                             2.20          h137c43b_0               conda-forge
  ld_impl_linux-aarch64             2.46.1        default_h1979696_103     conda-forge
  lerc                              4.3.0         h0e9b339_0               conda-forge
  libabseil                         20240722.0    cxx17_h18dbdb1_4         conda-forge
  libaec                            1.1.8         h30d59cc_0               conda-forge
  libarchive                        3.8.11        gpl_h1204ebd_100         conda-forge
  libarrow                          15.0.2        h12b0158_55_cpu          conda-forge
  libarrow-acero                    15.0.2        h4ac2013_55_cpu          conda-forge
  libarrow-dataset                  15.0.2        h4ac2013_55_cpu          conda-forge
  libarrow-substrait                15.0.2        h6e3694a_55_cpu          conda-forge
  libblas                           3.11.0        12_haddc8a3_openblas     conda-forge
  libbrotlicommon                   1.1.1         h384ecca_0               conda-forge
  libbrotlidec                      1.1.1         h011f0d3_0               conda-forge
  libbrotlienc                      1.1.1         hb247b97_0               conda-forge
  libcap                            2.78          hfcc8634_1               conda-forge
  libcblas                          3.11.0        12_hd72aa62_openblas     conda-forge
  libclang                          18.1.1        pypi_0                   pypi
  libcrc32c                         1.1.2         h4125222_0               conda-forge
  libcurl                           8.23.0        h86273da_0               conda-forge
  libdeflate                        1.26          h25425e3_0               conda-forge
  libedit                           3.1.20260512  pl5321hc48eb74_0         conda-forge
  libev                             4.33          h80f16a2_3               conda-forge
  libevent                          2.1.12        h5c01fa6_2               conda-forge
  libexpat                          2.9.0         h4154aff_0               conda-forge
  libffi                            3.7.0         hdaad0be_1               conda-forge
  libfreetype                       2.14.3        h8af1aa0_2               conda-forge
  libfreetype6                      2.14.3        h9cc7050_2               conda-forge
  libgcc                            16.2.0        h205dda4_7               conda-forge
  libgcc-ng                         16.2.0        he9431aa_7               conda-forge
  libgfortran                       16.2.0        he9431aa_7               conda-forge
  libgfortran5                      16.2.0        hc864f27_7               conda-forge
  libglib                           2.90.1        h417b6b3_3               conda-forge
  libgomp                           16.2.0        h8acb6b2_7               conda-forge
  libgoogle-cloud                   2.34.0        hccf9d24_0               conda-forge
  libgoogle-cloud-storage           2.34.0        hb9b2b65_0               conda-forge
  libgrpc                           1.67.1        hf7ccdd3_2               conda-forge
  libharfbuzz                       15.0.0        h8f7ccb3_0               conda-forge
  libiconv                          1.18          h1ea5142_3               conda-forge
  libjpeg-turbo                     3.2.1         h5bc82ec_0               conda-forge
  liblapack                         3.11.0        12_h88aeb00_openblas     conda-forge
  liblapacke                        3.11.0        12_hb558247_openblas     conda-forge
  liblzma                           5.8.3         he30d5cf_1               conda-forge
  libmamba                          2.10.0        py313hb57f740_3          conda-forge
  libmamba-spdlog                   2.10.0        h5b51a1f_3               conda-forge
  libmambapy                        2.10.0        py313h961c6c8_3          conda-forge
  libmpdec                          4.0.0         he30d5cf_2               conda-forge
  libmsgpack-c                      6.1.0         h7ac5ae9_7               conda-forge
  libnanoarrow                      0.9.0         h1238928_3               conda-forge
  libnghttp2                        1.71.0        h0d23a54_0               conda-forge
  libopenblas                       0.3.34        pthreads_h4148b7d_2      conda-forge
  libopentelemetry-cpp              1.18.0        h60b47f9_1               conda-forge
  libopentelemetry-cpp-headers      1.18.0        h8af1aa0_1               conda-forge
  libparquet                        15.0.2        hc2eb14d_55_cpu          conda-forge
  libpng                            1.6.59        hf9b7768_0               conda-forge
  libprotobuf                       5.28.3        h44a3b7b_1               conda-forge
  libpsl                            0.23.1        hb8431ed_1               conda-forge
  libpython                         3.13.18       h150030a_100_cp313       conda-forge
  libraqm                           0.11.0        hd2f8911_0               conda-forge
  libre2-11                         2024.07.02    h18dbdb1_2               conda-forge
  libsodium                         1.0.22        h29ee22c_3               conda-forge
  libsolv                           0.7.41        h6e0bd25_0               conda-forge
  libsqlite                         3.54.1        h399dd60_0               conda-forge
  libssh2                           1.11.1        h7572e3e_1               conda-forge
  libstdcxx                         16.2.0        hef695bb_7               conda-forge
  libstdcxx-ng                      16.2.0        hdbbeba8_7               conda-forge
  libsystemd                        262.2         hd1ea486_1               conda-forge
  libsystemd0                       262.2         hd1ea486_1               conda-forge
  libthrift                         0.21.0        h154c74f_0               conda-forge
  libtiff                           4.7.2         hab11da1_2               conda-forge
  libutf8proc                       2.10.0        hb15dbc2_0               conda-forge
  libuuid                           2.42.4        hd6fdeab_1               conda-forge
  libwebp-base                      1.6.0         ha2e29f5_1               conda-forge
  libxcb                            1.17.0        h3f04742_3               conda-forge
  libxml2                           2.15.4        h92b9305_1               conda-forge
  libxml2-16                        2.15.4        h2e5089f_1               conda-forge
  libzlib                           1.3.2         hdc9db2a_3               conda-forge
  llvmlite                          0.50.0        py313heb71fdf_0          conda-forge
  locket                            1.0.0         pyhd8ed1ab_0             conda-forge
  lz4                               4.4.5         py313h54ac7ee_2          conda-forge
  lz4-c                             1.10.0        hfb11796_2               conda-forge
  lzo                               2.10          h29ee22c_1003            conda-forge
  mako                              1.4.3         pyh5ded981_0             conda-forge
  mamba                             2.10.0        h36c825f_3               conda-forge
  markdown-it-py                    4.3.0         pypi_0                   pypi
  markupsafe                        3.0.4         py313hd50f550_4          conda-forge
  matplotlib-base                   3.11.2        py313hc3ff0d0_1          conda-forge
  matplotlib-inline                 0.2.2         pyhd8ed1ab_0             conda-forge
  mdurl                             0.1.2         pypi_0                   pypi
  menuinst                          2.5.2         pyhba3e0a1_4             conda-forge
  mistune                           3.4.0         pyh5ded981_0             conda-forge
  ml_dtypes                         0.6.0         pypi_0                   pypi
  mpc                               1.4.1         ha78d887_0               conda-forge
  mpfr                              4.2.2         h4b21e80_1               conda-forge
  mpmath                            1.4.1         pyhd8ed1ab_0             conda-forge
  msgpack-python                    1.2.4         py313hd336b04_0          conda-forge
  multidict                         7.2.1         py313h024482b_1          conda-forge
  munkres                           1.1.4         pyhd8ed1ab_1             conda-forge
  namex                             0.1.0         pypi_0                   pypi
  narwhals                          2.28.0        pyh5ded981_0             conda-forge
  nbclassic                         1.3.3         pyhcf101f3_0             conda-forge
  nbclient                          0.11.0        pyhcf101f3_1             conda-forge
  nbconvert-core                    7.17.2        pyh5ded981_0             conda-forge
  nbdime                            4.0.4         pyhcf101f3_0             conda-forge
  nbformat                          5.11.1        pyhcf101f3_0             conda-forge
  ncurses                           6.6           h2b6f883_1               conda-forge
  nest-asyncio                      1.6.0         pyhd8ed1ab_1             conda-forge
  nest-asyncio2                     1.7.4         pyh5ded981_0             conda-forge
  networkx                          3.7           pyhc364b38_0             conda-forge
  nlohmann_json                     3.12.0        h7ac5ae9_2               conda-forge
  nlohmann_json-abi                 3.12.0        h0f90c79_2               conda-forge
  notebook                          7.6.5         pyh5ded981_0             conda-forge
  notebook-shim                     0.2.4         pyhd8ed1ab_1             conda-forge
  numba                             0.68.1        py313h6aaf4cc_0          conda-forge
  numexpr                           2.14.2        py313h5421fab_1          conda-forge
  numpy                             2.5.5         py313h6bbad23_1          conda-forge
  nvidia-cublas-cu12                12.9.3.13     pypi_0                   pypi
  nvidia-cuda-cupti-cu12            12.9.79       pypi_0                   pypi
  nvidia-cuda-nvcc-cu12             12.9.86       pypi_0                   pypi
  nvidia-cuda-nvrtc-cu12            12.9.86       pypi_0                   pypi
  nvidia-cuda-runtime-cu12          12.9.79       pypi_0                   pypi
  nvidia-cudnn-cu12                 9.28.1.4      pypi_0                   pypi
  nvidia-cufft-cu12                 11.4.1.4      pypi_0                   pypi
  nvidia-curand-cu12                10.3.10.19    pypi_0                   pypi
  nvidia-cusolver-cu12              11.7.5.82     pypi_0                   pypi
  nvidia-cusparse-cu12              12.5.10.65    pypi_0                   pypi
  nvidia-nccl-cu12                  2.32.6        pypi_0                   pypi
  nvidia-nvjitlink-cu12             12.9.86       pypi_0                   pypi
  oauthlib                          4.0.1         pyh5ded981_0             conda-forge
  openblas                          0.3.34        pthreads_h193296c_2      conda-forge
  openjpeg                          2.5.4         h504851f_2               conda-forge
  openpyxl                          3.1.5         py313he42c5d8_4          conda-forge
  openssl                           3.6.5         he6ad1d5_0               conda-forge
  opt_einsum                        3.4.0         pypi_0                   pypi
  optree                            0.20.0        pypi_0                   pypi
  orc                               2.0.3         hdd485aa_2               conda-forge
  overrides                         7.7.0         pyhd8ed1ab_1             conda-forge
  packaging                         26.3          pyhc364b38_0             conda-forge
  pamela                            1.2.0         pyhd8ed1ab_1             conda-forge
  pandas                            3.1.1         np2py313h156232b_0       conda-forge
  pandocfilters                     1.5.1         pyh5ded981_0             conda-forge
  parso                             0.8.7         pyhcf101f3_0             conda-forge
  partd                             1.4.2         pyhd8ed1ab_0             conda-forge
  patsy                             1.0.3         pyhcf101f3_0             conda-forge
  pcre2                             10.49         he574923_0               conda-forge
  pexpect                           4.9.0         pyhd8ed1ab_1             conda-forge
  pillow                            13.0.0        py313h8f2a6e6_0          conda-forge
  pip                               26.2.2        pyh145f28c_2             conda-forge
  pixman                            0.46.4        h7ac5ae9_3               conda-forge
  platformdirs                      4.14.5        pyh5ded981_0             conda-forge
  pluggy                            1.7.0         pyh5ded981_0             conda-forge
  prometheus-cpp                    1.3.0         h82622d3_1               conda-forge
  prometheus_client                 0.26.0        pyhd8ed1ab_0             conda-forge
  prompt-toolkit                    3.0.53        pyha770c72_0             conda-forge
  propcache                         0.5.4         py313h024482b_3          conda-forge
  protobuf                          5.28.3        py313hb6a6212_0          conda-forge
  psutil                            7.2.2         py313he745173_4          conda-forge
  pthread-stubs                     0.4           h5bc82ec_1004            conda-forge
  ptyprocess                        0.7.0         pyhd8ed1ab_1             conda-forge
  pure_eval                         0.2.4         pyhd8ed1ab_0             conda-forge
  py-cpuinfo                        9.0.0         pyhd8ed1ab_1             conda-forge
  py-rattler                        0.28.1        py311h40f29f8_0          conda-forge
  pybind11-abi                      11            hc364b38_1               conda-forge
  pycares                           5.2.1         py313h8b4c791_0          conda-forge
  pycosat                           0.6.6         py313hc935821_6          conda-forge
  pycparser                         3.12          pyh5ded981_1             conda-forge
  pydantic                          2.14.3        pyh5ded981_0             conda-forge
  pydantic-core                     2.50.4        py313h568d67c_0          conda-forge
  pygments                          2.21.0        pyhcf101f3_0             conda-forge
  pyjwt                             2.15.1        pyh5ded981_0             conda-forge
  pyparsing                         3.3.3         pyh5ded981_0             conda-forge
  pyproject_hooks                   1.3.3         pyhd8ed1ab_0             conda-forge
  pytables                          3.11.1        py313h0e86ffc_8          conda-forge
  python                            3.13.18       hd0fdf85_100_cp313       conda-forge
  python-abi3                       3.13          h9bebd56_3               conda-forge
  python-build                      1.6.1         pyhc364b38_0             conda-forge
  python-dateutil                   4.0.0         pyh5ded981_0             conda-forge
  python-fastjsonschema             2.22.3        pyh5ded981_0             conda-forge
  python-gil                        3.13.18       h4df99d1_100             conda-forge
  python-installer                  1.1.0         pyhe730653_0             conda-forge
  python-json-logger                4.2.0         pyhd8ed1ab_0             conda-forge
  python-tzdata                     2026.6        pyh5ded981_0             conda-forge
  python_abi                        3.13          9_cp313                  conda-forge
  pyyaml                            6.0.3         py313hc2bfffb_3          conda-forge
  pyzmq                             27.3.0        py312h08ee891_0          conda-forge
  qhull                             2020.2        h7905edc_6               conda-forge
  re2                               2024.07.02    haa97905_2               conda-forge
  readline                          8.3           ha7194a6_1               conda-forge
  referencing                       0.37.0        pyhcf101f3_0             conda-forge
  reproc                            14.2.8.post0  hfb11796_0               conda-forge
  reproc-cpp                        14.2.8.post0  h63b641b_0               conda-forge
  requests                          2.34.2        pyhcf101f3_0             conda-forge
  rfc3339-validator                 0.1.4         pyhd8ed1ab_1             conda-forge
  rfc3986-validator                 0.1.1         pyh9f0ad1d_0             conda-forge
  rfc3987-syntax                    1.1.0         pyhe01879c_1             conda-forge
  rich                              15.0.0        pypi_0                   pypi
  rpds-py                           2026.9.1      py313h568d67c_0          conda-forge
  ruamel.yaml                       0.19.1        pyhcf101f3_0             conda-forge
  ruamel.yaml.clib                  0.2.15        py313he745173_5          conda-forge
  s2n                               1.5.11        h3caee7a_0               conda-forge
  scikit-image                      0.26.0        np2py313h8fbd862_0       conda-forge
  scikit-learn                      1.9.1         np2py313h156232b_1       conda-forge
  scipy                             1.18.1        py313h1e9609e_2          conda-forge
  seaborn                           0.13.2        hd8ed1ab_3               conda-forge
  seaborn-base                      0.13.2        pyhd8ed1ab_3             conda-forge
  send2trash                        2.2.0         pyh4a3486f_0             conda-forge
  setuptools                        84.2.1        pyhe730653_0             conda-forge
  simdjson                          5.1.1         h45ce4d5_0               conda-forge
  simpervisor                       1.0.0         pyhd8ed1ab_1             conda-forge
  six                               1.17.0        pyhe01879c_1             conda-forge
  smmap                             5.0.3         pyhcf101f3_1             conda-forge
  snappy                            1.2.2         h7d29b6f_2               conda-forge
  sniffio                           1.3.1         pyhd8ed1ab_2             conda-forge
  sortedcontainers                  2.4.0         pyhd8ed1ab_1             conda-forge
  soupsieve                         4.1.1         pyhd8ed1ab_0             conda-forge
  spdlog                            1.17.0        hb3fff47_2               conda-forge
  sqlalchemy                        2.1.8         py313he745173_1          conda-forge
  stack_data                        0.6.3         pyhd8ed1ab_1             conda-forge
  statsmodels                       0.15.0        np2py313h8ca85bb_2       conda-forge
  sympy                             1.14.0        pyh2585a3b_106           conda-forge
  tblib                             3.2.2         pyhcf101f3_0             conda-forge
  tensorflow                        2.21.0        pypi_0                   pypi
  termcolor                         3.3.0         pypi_0                   pypi
  terminado                         0.18.1        pyhc90fa1f_1             conda-forge
  threadpoolctl                     3.8.0         pyhc455866_0             conda-forge
  tifffile                          2026.11.12    pyhc364b38_0             conda-forge
  tinycss2                          1.4.0         pyhd8ed1ab_0             conda-forge
  tk                                8.6.13        noxft_hf03c496_4         conda-forge
  tomli                             2.5.0         pyh5ded981_0             conda-forge
  tomli-w                           1.2.0         pyhd8ed1ab_0             conda-forge
  toolz                             1.2.0         pyh5ded981_0             conda-forge
  tornado                           6.6.1         py313he745173_0          conda-forge
  tqdm                              4.70.1        pyhfa0c392_0             conda-forge
  traitlets                         5.16.1        pyhcf101f3_0             conda-forge
  truststore                        0.10.5        pyh5ded981_0             conda-forge
  typing-extensions                 4.16.0        h69aa097_0               conda-forge
  typing-inspection                 0.4.5         pyh5ded981_0             conda-forge
  typing_extensions                 4.16.0        pyhcf101f3_0             conda-forge
  typing_utils                      0.1.0         pyhd8ed1ab_1             conda-forge
  tzdata                            2026e         h5d301ff_0               conda-forge
  unearth                           0.19.0        pyhd8ed1ab_0             conda-forge
  uri-template                      1.3.0         pyhd8ed1ab_1             conda-forge
  uriparser                         0.9.8         h0a1ffab_0               conda-forge
  urllib3                           2.8.0         pyh5ded981_1             conda-forge
  wcwidth                           0.9.4         py311h7113396_0          conda-forge
  webcolors                         25.10.0       pyhd8ed1ab_0             conda-forge
  webencodings                      0.6.1         pyh5ded981_0             conda-forge
  websocket-client                  1.9.2         pyh5ded981_1             conda-forge
  wheel                             0.48.0        pypi_0                   pypi
  widgetsnbextension                4.0.16        pyhd8ed1ab_0             conda-forge
  wrapt                             2.5.2         py313he745173_0          conda-forge
  xlrd                              2.0.2         pyhd8ed1ab_0             conda-forge
  xorg-libice                       1.1.2         h80f16a2_0               conda-forge
  xorg-libsm                        1.2.6         hf23e593_1               conda-forge
  xorg-libx11                       1.8.14        h3f04742_0               conda-forge
  xorg-libxau                       1.0.12        h5bc82ec_2               conda-forge
  xorg-libxdmcp                     1.1.5         h5bc82ec_2               conda-forge
  xorg-libxext                      1.3.7         h5bc82ec_1               conda-forge
  xorg-libxrender                   0.9.13        h5bc82ec_0               conda-forge
  xyzservices                       2026.9.1      pyhd8ed1ab_0             conda-forge
  yaml                              0.2.5         h29ee22c_3               conda-forge
  yaml-cpp                          0.8.0         h7ac5ae9_1               conda-forge
  yarl                              1.25.1        py313h024482b_1          conda-forge
  zeromq                            4.3.5         h3469ab9_12              conda-forge
  zict                              3.0.0         pyhd8ed1ab_1             conda-forge
  zipp                              4.1.2         pyh5ded981_0             conda-forge
  zlib                              1.3.2         hdc9db2a_3               conda-forge
  zlib-ng                           2.3.3         h1024f78_1               conda-forge
  zstd                              1.5.7         h9d15635_7               conda-forge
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
binutils-aarch64-linux-gnu/now 2.46-3ubuntu2 arm64 [installed,local]
binutils-common/now 2.46-3ubuntu2 arm64 [installed,local]
binutils/now 2.46-3ubuntu2 arm64 [installed,local]
bsdutils/now 1:2.41.3-3ubuntu2.2 arm64 [installed,local]
bubblewrap/now 0.11.1-1ubuntu0.3 arm64 [installed,local]
build-essential/now 12.12ubuntu2.26.04.2 arm64 [installed,local]
bzip2/now 1.0.8-6ubuntu0.1 arm64 [installed,local]
ca-certificates/now 20260816ubuntu0.26.04.2 all [installed,local]
cm-super-minimal/now 0.3.4-17build1 all [installed,local]
cm-super/now 0.3.4-17build1 all [installed,local]
coreutils-from-uutils/now 0.0.0~ubuntu25 all [installed,local]
coreutils/now 9.5-1ubuntu2+0.0.0~ubuntu25 all [installed,local]
cpp-15-aarch64-linux-gnu/now 15.2.0-16ubuntu1 arm64 [installed,local]
cpp-15/now 15.2.0-16ubuntu1 arm64 [installed,local]
cpp-aarch64-linux-gnu/now 4:15.2.0-5ubuntu1 arm64 [installed,local]
cpp/now 4:15.2.0-5ubuntu1 arm64 [installed,local]
curl/now 8.18.0-1ubuntu2.8 arm64 [installed,local]
dash/now 0.5.12-12ubuntu3 arm64 [installed,local]
debconf/now 1.5.92 all [installed,local]
debianutils/now 5.23.2build1 arm64 [installed,local]
diffutils/now 1:3.12-1ubuntu0.1 arm64 [installed,local]
dpkg-dev/now 1.23.7ubuntu1 all [installed,local]
dpkg/now 1.23.7ubuntu1 arm64 [installed,local]
dvipng/now 1.18-1build1 arm64 [installed,local]
e2fsprogs/now 1.47.2-3ubuntu4 arm64 [installed,local]
ffmpeg/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
findutils/now 4.10.0-3build2 arm64 [installed,local]
fontconfig-config/now 2.17.1-3ubuntu1 arm64 [installed,local]
fontconfig/now 2.17.1-3ubuntu1 arm64 [installed,local]
fonts-liberation/now 1:2.1.5-3build1 all [installed,local]
fonts-lmodern/now 2.005-1build1 all [installed,local]
fonts-urw-base35/now 20200910-8build1 all [installed,local]
g++-15-aarch64-linux-gnu/now 15.2.0-16ubuntu1 arm64 [installed,local]
g++-15/now 15.2.0-16ubuntu1 arm64 [installed,local]
g++-aarch64-linux-gnu/now 4:15.2.0-5ubuntu1 arm64 [installed,local]
g++/now 4:15.2.0-5ubuntu1 arm64 [installed,local]
gcc-15-aarch64-linux-gnu/now 15.2.0-16ubuntu1 arm64 [installed,local]
gcc-15-base/now 15.2.0-16ubuntu1 arm64 [installed,local]
gcc-15/now 15.2.0-16ubuntu1 arm64 [installed,local]
gcc-16-base/now 16-20260322-1ubuntu1 arm64 [installed,local]
gcc-aarch64-linux-gnu/now 4:15.2.0-5ubuntu1 arm64 [installed,local]
gcc/now 4:15.2.0-5ubuntu1 arm64 [installed,local]
ghostscript/now 10.06.0~dfsg-3ubuntu1.2 arm64 [installed,local]
git-man/now 1:2.53.0-1ubuntu1.1 all [installed,local]
git/now 1:2.53.0-1ubuntu1.1 arm64 [installed,local]
glycin-loaders/now 2.1.5+ds-0ubuntu0.2 arm64 [installed,local]
glycin-thumbnailers/now 2.1.5+ds-0ubuntu0.2 arm64 [installed,local]
gnu-coreutils/now 9.7-3ubuntu2.1 arm64 [installed,local]
gpgv/now 2.4.8-4ubuntu3.1 arm64 [installed,local]
grep/now 3.12-1 arm64 [installed,local]
gzip/now 1.14-1~exp2ubuntu1.1 arm64 [installed,local]
hostname/now 3.25build1 arm64 [installed,local]
init-system-helpers/now 1.69 all [installed,local]
less/now 668-1build1 arm64 [installed,local]
libacl1/now 2.3.2-2 arm64 [installed,local]
libaom3/now 3.13.1-2ubuntu0.1 arm64 [installed,local]
libapache-pom-java/now 33-2build1 all [installed,local]
libapparmor1/now 5.0.2-0ubuntu1~26.04.1 arm64 [installed,local]
libapt-pkg7.0/now 3.2.1ubuntu0.1 arm64 [installed,local]
libasan8/now 16-20260322-1ubuntu1 arm64 [installed,local]
libasound2-data/now 1.2.15.3-1ubuntu1.1 all [installed,local]
libasound2t64/now 1.2.15.3-1ubuntu1.1 arm64 [installed,local]
libass9/now 1:0.17.4-2 arm64 [installed,local]
libasyncns0/now 0.8-7 arm64 [installed,local]
libatomic1/now 16-20260322-1ubuntu1 arm64 [installed,local]
libattr1/now 1:2.5.2-4ubuntu0.1 arm64 [installed,local]
libaudit-common/now 1:4.1.2-1ubuntu0.1 all [installed,local]
libaudit1/now 1:4.1.2-1ubuntu0.1 arm64 [installed,local]
libavahi-client3/now 0.8-18ubuntu1.1 arm64 [installed,local]
libavahi-common-data/now 0.8-18ubuntu1.1 arm64 [installed,local]
libavahi-common3/now 0.8-18ubuntu1.1 arm64 [installed,local]
libavc1394-0/now 0.5.4-5build4 arm64 [installed,local]
libavcodec62/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
libavdevice62/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
libavfilter11/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
libavformat62/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
libavutil60/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
libbinutils/now 2.46-3ubuntu2 arm64 [installed,local]
libblkid1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libbluray3/now 1:1.4.1-1 arm64 [installed,local]
libbrotli1/now 1.2.0-3ubuntu0.1 arm64 [installed,local]
libbs2b0/now 3.1.0+dfsg-8build1 arm64 [installed,local]
libbsd0/now 0.12.2-2build2 arm64 [installed,local]
libbz2-1.0/now 1.0.8-6ubuntu0.1 arm64 [installed,local]
libc-bin/now 2.43-2ubuntu2.7 arm64 [installed,local]
libc-dev-bin/now 2.43-2ubuntu2.7 arm64 [installed,local]
libc-gconv-modules-extra/now 2.43-2ubuntu2.7 arm64 [installed,local]
libc6-dev/now 2.43-2ubuntu2.7 arm64 [installed,local]
libc6/now 2.43-2ubuntu2.7 arm64 [installed,local]
libcairo-gobject2/now 1.18.4-3 arm64 [installed,local]
libcairo2/now 1.18.4-3 arm64 [installed,local]
libcap-ng0/now 0.8.5-4build5 arm64 [installed,local]
libcap2/now 1:2.75-10ubuntu2 arm64 [installed,local]
libcbor0.10/now 0.10.2-2ubuntu3 arm64 [installed,local]
libcc1-0/now 16-20260322-1ubuntu1 arm64 [installed,local]
libcdio-cdda2t64/now 10.2+2.0.2-2 arm64 [installed,local]
libcdio-paranoia2t64/now 10.2+2.0.2-2 arm64 [installed,local]
libcdio19t64/now 2.2.0-4build1 arm64 [installed,local]
libchromaprint1/now 1.6.0-2build1 arm64 [installed,local]
libcjson1/now 1.7.19-2 arm64 [installed,local]
libcodec2-1.2/now 1.2.0-4 arm64 [installed,local]
libcom-err2/now 1.47.2-3ubuntu4 arm64 [installed,local]
libcommons-logging-java/now 1.3.0-1ubuntu1 all [installed,local]
libcommons-parent-java/now 56-1build1 all [installed,local]
libcrypt-dev/now 1:4.5.1-1 arm64 [installed,local]
libcrypt1/now 1:4.5.1-1 arm64 [installed,local]
libctf-nobfd0/now 2.46-3ubuntu2 arm64 [installed,local]
libctf0/now 2.46-3ubuntu2 arm64 [installed,local]
libcups2t64/now 2.4.16-1ubuntu1.3 arm64 [installed,local]
libcurl3t64-gnutls/now 8.18.0-1ubuntu2.8 arm64 [installed,local]
libcurl4t64/now 8.18.0-1ubuntu2.8 arm64 [installed,local]
libdatrie1/now 0.2.14-1 arm64 [installed,local]
libdav1d7/now 1.5.3-1 arm64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-10ubuntu1 arm64 [installed,local]
libdbus-1-3/now 1.16.2-2ubuntu4 arm64 [installed,local]
libdc1394-25/now 2.2.6-6 arm64 [installed,local]
libdebconfclient0/now 0.280ubuntu1 arm64 [installed,local]
libdecor-0-0/now 0.2.5-1 arm64 [installed,local]
libdeflate0/now 1.23-2ubuntu1 arm64 [installed,local]
libdpkg-perl/now 1.23.7ubuntu1 all [installed,local]
libdrm-amdgpu1/now 2.4.131-1 arm64 [installed,local]
libdrm-common/now 2.4.131-1 all [installed,local]
libdrm2/now 2.4.131-1 arm64 [installed,local]
libdvdnav4/now 7.0.0-2 arm64 [installed,local]
libdvdread8t64/now 7.0.1-1 arm64 [installed,local]
libedit2/now 3.1-20251016-1 arm64 [installed,local]
libelf1t64/now 0.194-4 arm64 [installed,local]
liberror-perl/now 0.17030-1 all [installed,local]
libexpat1/now 2.7.4-1ubuntu0.2 arm64 [installed,local]
libext2fs2t64/now 1.47.2-3ubuntu4 arm64 [installed,local]
libffi8/now 3.5.2-4 arm64 [installed,local]
libfftw3-double3/now 3.3.10-2fakesync1build3 arm64 [installed,local]
libfido2-1/now 1.16.0-2build1 arm64 [installed,local]
libflac14/now 1.5.0+ds-5 arm64 [installed,local]
libflite1/now 2.2-7build1 arm64 [installed,local]
libfontbox-java/now 1:1.8.16-5 all [installed,local]
libfontconfig1/now 2.17.1-3ubuntu1 arm64 [installed,local]
libfontenc1/now 1:1.1.8-1build2 arm64 [installed,local]
libfreetype6/now 2.14.2+dfsg-1ubuntu0.2 arm64 [installed,local]
libfribidi0/now 1.0.16-5 arm64 [installed,local]
libgbm1/now 26.0.8-1ubuntu0.3 arm64 [installed,local]
libgcc-15-dev/now 15.2.0-16ubuntu1 arm64 [installed,local]
libgcc-s1/now 16-20260322-1ubuntu1 arm64 [installed,local]
libgcrypt20/now 1.12.0-2ubuntu1.1 arm64 [installed,local]
libgd3/now 2.3.3-13ubuntu2 arm64 [installed,local]
libgdbm-compat4t64/now 1.26-1build1 arm64 [installed,local]
libgdbm6t64/now 1.26-1build1 arm64 [installed,local]
libgdk-pixbuf-2.0-0/now 2.44.5+dfsg-4ubuntu1 arm64 [installed,local]
libgdk-pixbuf2.0-common/now 2.44.5+dfsg-4ubuntu1 all [installed,local]
libglib2.0-0t64/now 2.88.0-1ubuntu0.1 arm64 [installed,local]
libglycin-2-0/now 2.1.5+ds-0ubuntu0.2 arm64 [installed,local]
libgme0/now 0.6.4-1 arm64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-5ubuntu2 arm64 [installed,local]
libgnutls30t64/now 3.8.12-2ubuntu1.1 arm64 [installed,local]
libgomp1/now 16-20260322-1ubuntu1 arm64 [installed,local]
libgpg-error0/now 1.58-2 arm64 [installed,local]
libgprofng0/now 2.46-3ubuntu2 arm64 [installed,local]
libgraphite2-3/now 1.3.14-11ubuntu1.1 arm64 [installed,local]
libgs-common/now 10.06.0~dfsg-3ubuntu1.2 all [installed,local]
libgs10-common/now 10.06.0~dfsg-3ubuntu1.2 all [installed,local]
libgs10/now 10.06.0~dfsg-3ubuntu1.2 arm64 [installed,local]
libgsm1/now 1.0.23-2 arm64 [installed,local]
libgssapi-krb5-2/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
libharfbuzz0b/now 12.3.2-2 arm64 [installed,local]
libheif-plugin-aomdec/now 1.21.2-3ubuntu0.7 arm64 [installed,local]
libheif1/now 1.21.2-3ubuntu0.7 arm64 [installed,local]
libhogweed6t64/now 3.10.2-1 arm64 [installed,local]
libhwasan0/now 16-20260322-1ubuntu1 arm64 [installed,local]
libhwy1t64/now 1.3.0-2 arm64 [installed,local]
libice6/now 2:1.1.1-1build1 arm64 [installed,local]
libicu78/now 78.2-2ubuntu1 arm64 [installed,local]
libidn12/now 1.43-2ubuntu0.26.04.1 arm64 [installed,local]
libidn2-0/now 2.3.8-4build1 arm64 [installed,local]
libiec61883-0/now 1.2.0-8 arm64 [installed,local]
libijs-0.35/now 0.35-16 arm64 [installed,local]
libimagequant0/now 4.4.1-1 arm64 [installed,local]
libisl23/now 0.27-1build1 arm64 [installed,local]
libitm1/now 16-20260322-1ubuntu1 arm64 [installed,local]
libjack-jackd2-0/now 1.9.22~dfsg-5build1 arm64 [installed,local]
libjansson4/now 2.14-2build4 arm64 [installed,local]
libjbig0/now 2.1-6.1ubuntu3 arm64 [installed,local]
libjbig2dec0/now 0.20-1ubuntu0.26.04.1 arm64 [installed,local]
libjpeg-turbo8/now 2.1.5-4ubuntu4 arm64 [installed,local]
libjpeg8/now 8c-2ubuntu12 arm64 [installed,local]
libjxl0.11/now 0.11.1-6ubuntu4.2 arm64 [installed,local]
libk5crypto3/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
libkeyutils1/now 1.6.3-6ubuntu3 arm64 [installed,local]
libkpathsea6/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libkrb5-3/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
libkrb5support0/now 1.22.1-2ubuntu4.1 arm64 [installed,local]
liblcms2-2/now 2.17-1ubuntu0.2 arm64 [installed,local]
libldap-common/now 2.6.10+dfsg-1ubuntu5 all [installed,local]
libldap2/now 2.6.10+dfsg-1ubuntu5 arm64 [installed,local]
liblerc4/now 4.0.0+ds-5ubuntu2 arm64 [installed,local]
liblilv-0-0/now 0.26.2-1 arm64 [installed,local]
libllvm21/now 1:21.1.8-6ubuntu1 arm64 [installed,local]
liblsan0/now 16-20260322-1ubuntu1 arm64 [installed,local]
liblua5.4-0/now 5.4.8-1build1 arm64 [installed,local]
liblz4-1/now 1.10.0-8 arm64 [installed,local]
liblzma5/now 5.8.3-1ubuntu0.1 arm64 [installed,local]
libmbedcrypto16/now 3.6.5-0.1ubuntu2 arm64 [installed,local]
libmd0/now 1.1.0-2build4 arm64 [installed,local]
libmount1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libmp3lame0/now 3.101~svn6525+dfsg-2ubuntu0.1 arm64 [installed,local]
libmpc3/now 1.3.1-3 arm64 [installed,local]
libmpfi0/now 1.5.4+ds-4build1 arm64 [installed,local]
libmpfr6/now 4.2.2-3 arm64 [installed,local]
libmpg123-0t64/now 1.33.3-2 arm64 [installed,local]
libmysofa1/now 1.3.3+dfsg-1ubuntu2 arm64 [installed,local]
libncursesw6/now 6.6+20251231-1 arm64 [installed,local]
libnettle8t64/now 3.10.2-1 arm64 [installed,local]
libnghttp2-14/now 1.68.0-2ubuntu0.2 arm64 [installed,local]
libnorm1t64/now 1.5.9+dfsg-4 arm64 [installed,local]
libnuma1/now 2.0.19-1build1 arm64 [installed,local]
libogg0/now 1.3.6-2 arm64 [installed,local]
libopenal-data/now 1:1.25.1-2 all [installed,local]
libopenal1/now 1:1.25.1-2 arm64 [installed,local]
libopenjp2-7/now 2.5.4-1ubuntu0.1 arm64 [installed,local]
libopenmpt0t64/now 0.8.4-1 arm64 [installed,local]
libopus0/now 1.6.1-1 arm64 [installed,local]
libp11-kit0/now 0.26.2-2 arm64 [installed,local]
libpam-modules-bin/now 1.7.0-5ubuntu3.2 arm64 [installed,local]
libpam-modules/now 1.7.0-5ubuntu3.2 arm64 [installed,local]
libpam-runtime/now 1.7.0-5ubuntu3.2 all [installed,local]
libpam0g/now 1.7.0-5ubuntu3.2 arm64 [installed,local]
libpango-1.0-0/now 1.57.0-1 arm64 [installed,local]
libpangocairo-1.0-0/now 1.57.0-1 arm64 [installed,local]
libpangoft2-1.0-0/now 1.57.0-1 arm64 [installed,local]
libpaper-utils/now 2.2.5-0.3maysync1 arm64 [installed,local]
libpaper2/now 2.2.5-0.3maysync1 arm64 [installed,local]
libpcre2-8-0/now 10.46-1ubuntu0.1 arm64 [installed,local]
libpdfbox-java/now 1:1.8.16-5 all [installed,local]
libperl5.40/now 5.40.1-7ubuntu0.4 arm64 [installed,local]
libpgm-5.3-0t64/now 5.3.128~dfsg-2.1build2 arm64 [installed,local]
libpixman-1-0/now 0.46.4-1 arm64 [installed,local]
libplacebo360/now 7.360.0-3 arm64 [installed,local]
libpng16-16t64/now 1.6.57-1ubuntu0.1 arm64 [installed,local]
libpotrace0/now 1.16-2build2 arm64 [installed,local]
libproc2-0/now 2:4.0.4-9ubuntu1 arm64 [installed,local]
libpsl5t64/now 0.21.2-1.1build2 arm64 [installed,local]
libptexenc1/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libpulse0/now 1:17.0+dfsg1-2ubuntu4 arm64 [installed,local]
libpython3-stdlib/now 3.14.3-0ubuntu2 arm64 [installed,local]
libpython3.14-minimal/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
libpython3.14-stdlib/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
librabbitmq4/now 0.15.0-1ubuntu0.26.04.2 arm64 [installed,local]
librav1e0.8/now 0.8.1-7 arm64 [installed,local]
libraw1394-11/now 2.1.2-2build4 arm64 [installed,local]
libreadline8t64/now 8.3-4 arm64 [installed,local]
librist4/now 0.2.11+dfsg-1build1 arm64 [installed,local]
librsvg2-2/now 2.61.3+dfsg-3ubuntu0.1 arm64 [installed,local]
librtmp1/now 2.4+20151223.gitfa8646d.1-3 arm64 [installed,local]
librubberband3/now 4.0.0+dfsg-2ubuntu1 arm64 [installed,local]
libsamplerate0/now 0.2.2-4build2 arm64 [installed,local]
libsasl2-2/now 2.1.28+dfsg1-9ubuntu3 arm64 [installed,local]
libsasl2-modules-db/now 2.1.28+dfsg1-9ubuntu3 arm64 [installed,local]
libsdl2-2.0-0/now 2.32.10+dfsg-6 arm64 [installed,local]
libsdl2-classic/now 2.32.10+dfsg-6 arm64 [installed,local]
libseccomp2/now 2.6.0-2ubuntu5 arm64 [installed,local]
libselinux1/now 3.9-4build1 arm64 [installed,local]
libsemanage-common/now 3.9-1build1 all [installed,local]
libsemanage2/now 3.9-1build1 arm64 [installed,local]
libsensors-config/now 1:3.6.2-2build1 all [installed,local]
libsensors5/now 1:3.6.2-2build1 arm64 [installed,local]
libsepol2/now 3.9-2 arm64 [installed,local]
libserd-0-0/now 0.32.6-1 arm64 [installed,local]
libsframe3/now 2.46-3ubuntu2 arm64 [installed,local]
libsharpyuv0/now 1.5.0-0.1build1 arm64 [installed,local]
libshine3/now 3.1.1-3build1 arm64 [installed,local]
libsm6/now 2:1.2.6-1build1 arm64 [installed,local]
libsmartcols1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libsnappy1v5/now 1.2.2-2 arm64 [installed,local]
libsndfile1/now 1.2.2-4 arm64 [installed,local]
libsodium23/now 1.0.18-2 arm64 [installed,local]
libsord-0-0/now 0.16.20-1 arm64 [installed,local]
libsoxr0/now 0.1.3-4.1 arm64 [installed,local]
libspeex1/now 1.2.1-3build1 arm64 [installed,local]
libsqlite3-0/now 3.46.1-9ubuntu0.3 arm64 [installed,local]
libsratom-0-0/now 0.6.20-1 arm64 [installed,local]
libsrt1.5-gnutls/now 1.5.4-3 arm64 [installed,local]
libss2/now 1.47.2-3ubuntu4 arm64 [installed,local]
libssh-4/now 0.11.3-1ubuntu2.1 arm64 [installed,local]
libssh2-1t64/now 1.11.1-1ubuntu0.26.04.4 arm64 [installed,local]
libssl3t64/now 3.5.5-1ubuntu3.7 arm64 [installed,local]
libstdc++-15-dev/now 15.2.0-16ubuntu1 arm64 [installed,local]
libstdc++6/now 16-20260322-1ubuntu1 arm64 [installed,local]
libsvtav1enc2/now 2.3.0+dfsg-1build1 arm64 [installed,local]
libswresample6/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
libswscale9/now 7:8.0.1-3ubuntu2 arm64 [installed,local]
libsynctex2/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libsystemd0/now 259.9-0ubuntu0.1 arm64 [installed,local]
libtasn1-6/now 4.21.0-2 arm64 [installed,local]
libteckit0/now 2.5.13+ds-1 arm64 [installed,local]
libtexlua53-5/now 2025.20250727.75242+ds-5build1 arm64 [installed,local]
libtext-charwidth-perl/now 0.04-11build4 arm64 [installed,local]
libtext-wrapi18n-perl/now 0.06-10 all [installed,local]
libthai-data/now 0.1.30-1 all [installed,local]
libthai0/now 0.1.30-1 arm64 [installed,local]
libtheoradec2/now 1.2.0+dfsg-6 arm64 [installed,local]
libtheoraenc2/now 1.2.0+dfsg-6 arm64 [installed,local]
libtiff6/now 4.7.0-3ubuntu5 arm64 [installed,local]
libtinfo6/now 6.6+20251231-1 arm64 [installed,local]
libtsan2/now 16-20260322-1ubuntu1 arm64 [installed,local]
libtwolame0/now 0.4.0-2build4 arm64 [installed,local]
libubsan1/now 16-20260322-1ubuntu1 arm64 [installed,local]
libudev1/now 259.9-0ubuntu0.1 arm64 [installed,local]
libudfread3/now 1.2.0-2 arm64 [installed,local]
libunibreak6/now 6.1-3build1 arm64 [installed,local]
libunistring5/now 1.3-2build1 arm64 [installed,local]
libusb-1.0-0/now 2:1.0.29-2build1 arm64 [installed,local]
libuuid1/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
libva-drm2/now 2.23.0-1ubuntu1 arm64 [installed,local]
libva-x11-2/now 2.23.0-1ubuntu1 arm64 [installed,local]
libva2/now 2.23.0-1ubuntu1 arm64 [installed,local]
libvdpau1/now 1.5-4 arm64 [installed,local]
libvidstab1.1/now 1.1.0-2.1 arm64 [installed,local]
libvorbis0a/now 1.3.7-3build2 arm64 [installed,local]
libvorbisenc2/now 1.3.7-3build2 arm64 [installed,local]
libvorbisfile3/now 1.3.7-3build2 arm64 [installed,local]
libvpx12/now 1.16.0-3 arm64 [installed,local]
libvulkan1/now 1.4.341.0-1 arm64 [installed,local]
libwayland-client0/now 1.24.0-2 arm64 [installed,local]
libwayland-cursor0/now 1.24.0-2 arm64 [installed,local]
libwayland-egl1/now 1.24.0-2 arm64 [installed,local]
libwebp7/now 1.5.0-0.1build1 arm64 [installed,local]
libwebpmux3/now 1.5.0-0.1build1 arm64 [installed,local]
libx11-6/now 2:1.8.13-1ubuntu0.1 arm64 [installed,local]
libx11-data/now 2:1.8.13-1ubuntu0.1 all [installed,local]
libx11-xcb1/now 2:1.8.13-1ubuntu0.1 arm64 [installed,local]
libx264-165/now 2:0.165.3222+gitb35605ac-3build1 arm64 [installed,local]
libx265-215/now 4.1-4 arm64 [installed,local]
libxau6/now 1:1.0.11-1build2 arm64 [installed,local]
libxaw7/now 2:1.0.16-1build1 arm64 [installed,local]
libxcb-dri3-0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-present0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-randr0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-render0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-shape0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-shm0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-sync1/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb-xfixes0/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcb1/now 1.17.0-2ubuntu1 arm64 [installed,local]
libxcursor1/now 1:1.2.3-1build1 arm64 [installed,local]
libxdmcp6/now 1:1.1.5-2 arm64 [installed,local]
libxext6/now 2:1.3.4-1build3 arm64 [installed,local]
libxfixes3/now 1:6.0.0-2build2 arm64 [installed,local]
libxi6/now 2:1.8.2-2 arm64 [installed,local]
libxkbcommon0/now 1.13.1-1 arm64 [installed,local]
libxml2-16/now 2.15.2+dfsg-0.1ubuntu0.3 arm64 [installed,local]
libxmu6/now 2:1.1.3-4 arm64 [installed,local]
libxpm4/now 1:3.5.17-1ubuntu0.26.04.2 arm64 [installed,local]
libxrandr2/now 2:1.5.4-1build1 arm64 [installed,local]
libxrender1/now 1:0.9.12-1build1 arm64 [installed,local]
libxshmfence1/now 1.3.3-1build1 arm64 [installed,local]
libxss1/now 1:1.2.3-1build4 arm64 [installed,local]
libxt6t64/now 1:1.2.1-1.3build1 arm64 [installed,local]
libxv1/now 2:1.0.13-1 arm64 [installed,local]
libxvidcore4/now 2:1.3.7-3 arm64 [installed,local]
libxxhash0/now 0.8.3-2build1 arm64 [installed,local]
libyaml-0-2/now 0.2.5-2build3 arm64 [installed,local]
libzimg2/now 3.0.6+ds1-1 arm64 [installed,local]
libzix-0-0/now 0.8.0-1 arm64 [installed,local]
libzmq5/now 4.3.5-1build3 arm64 [installed,local]
libzstd1/now 1.5.7+dfsg-3 arm64 [installed,local]
libzvbi-common/now 0.2.44-1ubuntu2 all [installed,local]
libzvbi0t64/now 0.2.44-1ubuntu2 arm64 [installed,local]
libzzip-0-13t64/now 0.13.78+dfsg.1-0.2 arm64 [installed,local]
linux-libc-dev/now 7.0.0-43.43 arm64 [installed,local]
locales/now 2.43-2ubuntu2.7 all [installed,local]
login.defs/now 1:4.17.4-2ubuntu3 all [installed,local]
login/now 1:4.16.0-2+really2.41.3-3ubuntu2.2 arm64 [installed,local]
logsave/now 1.47.2-3ubuntu4 arm64 [installed,local]
lto-disabled-list/now 79 all [installed,local]
make/now 4.4.1-3 arm64 [installed,local]
mawk/now 1.3.4.20260129-1 arm64 [installed,local]
media-types/now 14.0.0build1 all [installed,local]
mesa-libgallium/now 26.0.8-1ubuntu0.3 arm64 [installed,local]
mount/now 2.41.3-3ubuntu2.2 arm64 [installed,local]
nano-tiny/now 8.7.1-1ubuntu0.1 arm64 [installed,local]
ncurses-base/now 6.6+20251231-1 all [installed,local]
ncurses-bin/now 6.6+20251231-1 arm64 [installed,local]
netbase/now 6.5build1 all [installed,local]
ocl-icd-libopencl1/now 2.3.4-1 arm64 [installed,local]
openssh-client/now 1:10.2p1-2ubuntu3.8 arm64 [installed,local]
openssl-provider-legacy/now 3.5.5-1ubuntu3.7 arm64 [installed,local]
openssl/now 3.5.5-1ubuntu3.7 arm64 [installed,local]
pandoc-data/now 3.7.0.2-1build1 all [installed,local]
pandoc/now 3.7.0.2+ds-1 arm64 [installed,local]
passwd/now 1:4.17.4-2ubuntu3 arm64 [installed,local]
patch/now 2.8-2build1 arm64 [installed,local]
perl-base/now 5.40.1-7ubuntu0.4 arm64 [installed,local]
perl-modules-5.40/now 5.40.1-7ubuntu0.4 all [installed,local]
perl/now 5.40.1-7ubuntu0.4 arm64 [installed,local]
pfb2t1c2pfb/now 0.3-11build2 arm64 [installed,local]
poppler-data/now 0.4.12-1build1 all [installed,local]
preview-latex-style/now 13.2-1.1 all [installed,local]
procps/now 2:4.0.4-9ubuntu1 arm64 [installed,local]
python3-minimal/now 3.14.3-0ubuntu2 arm64 [installed,local]
python3.14-minimal/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
python3.14/now 3.14.4-1ubuntu0.2 arm64 [installed,local]
python3/now 3.14.3-0ubuntu2 arm64 [installed,local]
readline-common/now 8.3-4 all [installed,local]
rpcsvc-proto/now 1.4.3-1build1 arm64 [installed,local]
run-one/now 1.17-0ubuntu3 all [installed,local]
rust-coreutils/now 0.10.0-1ubuntu2~26.04.1 arm64 [installed,local]
sed/now 4.9-2ubuntu1 arm64 [installed,local]
sensible-utils/now 0.0.26build1 all [installed,local]
shared-mime-info/now 2.4-5build3 arm64 [installed,local]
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
xfonts-encodings/now 1:1.0.5-0ubuntu3 all [installed,local]
xfonts-utils/now 1:7.7+7build1 arm64 [installed,local]
xkb-data/now 2.46-2 all [installed,local]
xz-utils/now 5.8.3-1ubuntu0.1 arm64 [installed,local]
zlib1g/now 1:1.3.dfsg+really1.3.1-1ubuntu3.2 arm64 [installed,local]
```
