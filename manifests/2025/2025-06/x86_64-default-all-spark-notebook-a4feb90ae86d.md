# Build manifest for image: all-spark-notebook:a4feb90ae86d

## Build Info

- Build timestamp: 2025-06-30T04:19:58Z
- Docker image: `quay.io/mathbunnyru/all-spark-notebook:a4feb90ae86d`
- Docker image size: 5.42GB
- Git commit SHA: [a4feb90ae86da97b29761ba91dfec595184a9f08](https://github.com/mathbunnyru/docker-stacks/commit/a4feb90ae86da97b29761ba91dfec595184a9f08)
- Git commit message:

```text
Bump stefanzweifel/git-auto-commit-action from 5.2.0 to 6.0.1 (#2303)

Bumps [stefanzweifel/git-auto-commit-action](https://github.com/stefanzweifel/git-auto-commit-action) from 5.2.0 to 6.0.1.
- [Release notes](https://github.com/stefanzweifel/git-auto-commit-action/releases)
- [Changelog](https://github.com/stefanzweifel/git-auto-commit-action/blob/master/CHANGELOG.md)
- [Commits](https://github.com/stefanzweifel/git-auto-commit-action/compare/b863ae1933cb653a53c021fe36dbb774e1fb9403...778341af668090896ca464160c2def5d1d1a3eb0)

---
updated-dependencies:
- dependency-name: stefanzweifel/git-auto-commit-action
  dependency-version: 6.0.1
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
```

## Python Packages

Python 3.12.11

`conda info`:

```text
     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 25.5.1
    conda-build version : not installed
         python version : 3.12.11.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=zen2
                          __conda=25.5.1=0
                          __glibc=2.39=0
                          __linux=6.11.0=0
                          __unix=0=0
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
               platform : linux-64
             user-agent : conda/25.5.1 requests/2.32.4 CPython/3.12.11 Linux/6.11.0-1015-azure ubuntu/24.04.2 glibc/2.39 solver/libmamba conda-libmamba-solver/25.4.0 libmambapy/2.3.0
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

`mamba info`:

```text
       libmamba version : 2.3.0
          mamba version : 2.3.0
           curl version : libcurl/8.14.1 OpenSSL/3.5.0 zlib/1.3.1 zstd/1.5.7 libssh2/1.11.1 nghttp2/1.64.0
     libarchive version : libarchive 3.8.1 zlib/1.3.1 liblzma/5.8.1 bz2lib/1.0.8 liblz4/1.10.0 libzstd/1.5.7 liblzo2/2.10 openssl/3.5.0 libb2/bundled
       envs directories : /opt/conda/envs
          package cache : /opt/conda/pkgs
                          /home/jovyan/.mamba/pkgs
            environment : base
           env location : /opt/conda
      user config files : /home/jovyan/.mambarc
 populated config files : /opt/conda/.condarc
       virtual packages : __unix=0=0
                          __linux=6.11.0=0
                          __glibc=2.39=0
                          __archspec=1=x86_64_v3
               channels : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
       base environment : /opt/conda
               platform : linux-64
```

`mamba list`:

```text
List of packages in environment: "/opt/conda"

  Name                              Version         Build                    Channel
──────────────────────────────────────────────────────────────────────────────────────────
  _libgcc_mutex                     0.1             conda_forge              conda-forge
  _openmp_mutex                     4.5             2_gnu                    conda-forge
  _r-mutex                          1.0.1           anacondar_1              conda-forge
  alembic                           1.16.2          pyhd8ed1ab_0             conda-forge
  altair                            5.5.0           pyhd8ed1ab_1             conda-forge
  annotated-types                   0.7.0           pyhd8ed1ab_1             conda-forge
  anyio                             4.9.0           pyh29332c3_0             conda-forge
  aom                               3.9.1           hac33072_0               conda-forge
  archspec                          0.2.5           pyhd8ed1ab_0             conda-forge
  argon2-cffi                       25.1.0          pyhd8ed1ab_0             conda-forge
  argon2-cffi-bindings              21.2.0          py312h66e93f0_5          conda-forge
  arrow                             1.3.0           pyhd8ed1ab_1             conda-forge
  asttokens                         3.0.0           pyhd8ed1ab_1             conda-forge
  async-lru                         2.0.5           pyh29332c3_0             conda-forge
  async_generator                   1.10            pyhd8ed1ab_2             conda-forge
  attrs                             25.3.0          pyh71513ae_0             conda-forge
  aws-c-auth                        0.9.0           hbfa7f16_15              conda-forge
  aws-c-cal                         0.9.2           h5e3027f_0               conda-forge
  aws-c-common                      0.12.3          hb9d3cd8_0               conda-forge
  aws-c-compression                 0.3.1           hafb2847_5               conda-forge
  aws-c-event-stream                0.5.4           h76f0014_12              conda-forge
  aws-c-http                        0.10.2          h015de20_2               conda-forge
  aws-c-io                          0.20.1          hdfce8c9_0               conda-forge
  aws-c-mqtt                        0.13.1          h1e5e6c0_3               conda-forge
  aws-c-s3                          0.8.3           h5e174a9_0               conda-forge
  aws-c-sdkutils                    0.2.4           hafb2847_0               conda-forge
  aws-checksums                     0.2.7           hafb2847_1               conda-forge
  aws-crt-cpp                       0.32.10         hff780f1_1               conda-forge
  aws-sdk-cpp                       1.11.510        h937e755_12              conda-forge
  azure-core-cpp                    1.14.0          h5cfcd09_0               conda-forge
  azure-identity-cpp                1.10.0          h113e628_0               conda-forge
  azure-storage-blobs-cpp           12.13.0         h3cf044e_1               conda-forge
  azure-storage-common-cpp          12.8.0          h736e048_1               conda-forge
  azure-storage-files-datalake-cpp  12.12.0         ha633028_1               conda-forge
  babel                             2.17.0          pyhd8ed1ab_0             conda-forge
  beautifulsoup4                    4.13.4          pyha770c72_0             conda-forge
  binutils_impl_linux-64            2.43            h4bf12b8_5               conda-forge
  blas                              2.132           openblas                 conda-forge
  blas-devel                        3.9.0           32_h1ea3ea9_openblas     conda-forge
  bleach                            6.2.0           pyh29332c3_4             conda-forge
  bleach-with-css                   6.2.0           h82add2a_4               conda-forge
  blinker                           1.9.0           pyhff2d567_0             conda-forge
  blosc                             1.21.6          he440d0b_1               conda-forge
  bokeh                             3.7.3           pyhd8ed1ab_0             conda-forge
  boltons                           25.0.0          pyhd8ed1ab_0             conda-forge
  bottleneck                        1.5.0           py312hc0a28a1_0          conda-forge
  brotli                            1.1.0           hb9d3cd8_3               conda-forge
  brotli-bin                        1.1.0           hb9d3cd8_3               conda-forge
  brotli-python                     1.1.0           py312h2ec8cdc_3          conda-forge
  brunsli                           0.1             h9c3ff4c_0               conda-forge
  bwidget                           1.10.1          ha770c72_1               conda-forge
  bzip2                             1.0.8           h4bc722e_7               conda-forge
  c-ares                            1.34.5          hb9d3cd8_0               conda-forge
  c-blosc2                          2.19.0          h3122c55_0               conda-forge
  ca-certificates                   2025.6.15       hbd8a1cb_0               conda-forge
  cached-property                   1.5.2           hd8ed1ab_1               conda-forge
  cached_property                   1.5.2           pyha770c72_1             conda-forge
  cairo                             1.18.4          h3394656_0               conda-forge
  certifi                           2025.6.15       pyhd8ed1ab_0             conda-forge
  certipy                           0.2.2           pyhd8ed1ab_0             conda-forge
  cffi                              1.17.1          py312h06ac9bb_0          conda-forge
  charls                            2.4.2           h59595ed_0               conda-forge
  charset-normalizer                3.4.2           pyhd8ed1ab_0             conda-forge
  click                             8.2.1           pyh707e725_0             conda-forge
  cloudpickle                       3.1.1           pyhd8ed1ab_0             conda-forge
  colorama                          0.4.6           pyhd8ed1ab_1             conda-forge
  comm                              0.2.2           pyhd8ed1ab_1             conda-forge
  conda                             25.5.1          py312h7900ff3_0          conda-forge
  conda-libmamba-solver             25.4.0          pyhd8ed1ab_0             conda-forge
  conda-package-handling            2.4.0           pyh7900ff3_2             conda-forge
  conda-package-streaming           0.11.0          pyhd8ed1ab_1             conda-forge
  contourpy                         1.3.2           py312h68727a3_0          conda-forge
  cpp-expected                      1.1.0           hff21bea_1               conda-forge
  cpython                           3.12.11         py312hd8ed1ab_0          conda-forge
  cryptography                      45.0.4          py312hda17c39_0          conda-forge
  curl                              8.14.1          h332b0f4_0               conda-forge
  cycler                            0.12.1          pyhd8ed1ab_1             conda-forge
  cython                            3.1.2           py312h2614dfc_2          conda-forge
  cytoolz                           1.0.1           py312h66e93f0_0          conda-forge
  dask                              2025.5.1        pyhd8ed1ab_0             conda-forge
  dask-core                         2025.5.1        pyhd8ed1ab_0             conda-forge
  dav1d                             1.2.1           hd590300_0               conda-forge
  debugpy                           1.8.14          py312h2ec8cdc_0          conda-forge
  decorator                         5.2.1           pyhd8ed1ab_0             conda-forge
  defusedxml                        0.7.1           pyhd8ed1ab_0             conda-forge
  dill                              0.4.0           pyhd8ed1ab_0             conda-forge
  distributed                       2025.5.1        pyhd8ed1ab_0             conda-forge
  distro                            1.9.0           pyhd8ed1ab_1             conda-forge
  et_xmlfile                        2.0.0           pyhd8ed1ab_1             conda-forge
  exceptiongroup                    1.3.0           pyhd8ed1ab_0             conda-forge
  executing                         2.2.0           pyhd8ed1ab_0             conda-forge
  fmt                               11.1.4          h07f6e7f_1               conda-forge
  font-ttf-dejavu-sans-mono         2.37            hab24e00_0               conda-forge
  font-ttf-inconsolata              3.000           h77eed37_0               conda-forge
  font-ttf-source-code-pro          2.038           h77eed37_0               conda-forge
  font-ttf-ubuntu                   0.83            h77eed37_3               conda-forge
  fontconfig                        2.15.0          h7e30c49_1               conda-forge
  fonts-conda-ecosystem             1               0                        conda-forge
  fonts-conda-forge                 1               0                        conda-forge
  fonttools                         4.58.4          py312h178313f_0          conda-forge
  fqdn                              1.5.1           pyhd8ed1ab_1             conda-forge
  freetype                          2.13.3          ha770c72_1               conda-forge
  fribidi                           1.0.10          h36c2ea0_0               conda-forge
  frozendict                        2.4.6           py312h66e93f0_0          conda-forge
  fsspec                            2025.5.1        pyhd8ed1ab_0             conda-forge
  gcc_impl_linux-64                 15.1.0          h4393ad2_3               conda-forge
  gflags                            2.2.2           h5888daf_1005            conda-forge
  gfortran_impl_linux-64            15.1.0          h3b9cdf2_3               conda-forge
  giflib                            5.2.2           hd590300_0               conda-forge
  gitdb                             4.0.12          pyhd8ed1ab_0             conda-forge
  gitpython                         3.1.44          pyhff2d567_0             conda-forge
  glog                              0.7.1           hbabe93e_0               conda-forge
  gmp                               6.3.0           hac33072_2               conda-forge
  gmpy2                             2.2.1           py312h7201bc8_0          conda-forge
  googleapis-common-protos          1.70.0          pyhd8ed1ab_0             conda-forge
  graphite2                         1.3.14          h5888daf_0               conda-forge
  greenlet                          3.2.3           py312h2ec8cdc_0          conda-forge
  grpcio                            1.71.0          py312hdcb7bd4_1          conda-forge
  grpcio-status                     1.71.0          pyhd8ed1ab_0             conda-forge
  gsl                               2.7             he838d99_0               conda-forge
  gxx_impl_linux-64                 15.1.0          h6a1bac1_3               conda-forge
  h11                               0.16.0          pyhd8ed1ab_0             conda-forge
  h2                                4.2.0           pyhd8ed1ab_0             conda-forge
  h5py                              3.14.0          nompi_py312h3faca00_100  conda-forge
  harfbuzz                          11.2.1          h3beb420_0               conda-forge
  hdf5                              1.14.6          nompi_h2d575fe_101       conda-forge
  hpack                             4.1.0           pyhd8ed1ab_0             conda-forge
  httpcore                          1.0.9           pyh29332c3_0             conda-forge
  httpx                             0.28.1          pyhd8ed1ab_0             conda-forge
  hyperframe                        6.1.0           pyhd8ed1ab_0             conda-forge
  icu                               75.1            he02047a_0               conda-forge
  idna                              3.10            pyhd8ed1ab_1             conda-forge
  imagecodecs                       2025.3.30       py312h6cec22d_2          conda-forge
  imageio                           2.37.0          pyhfb79c49_0             conda-forge
  importlib-metadata                8.7.0           pyhe01879c_1             conda-forge
  importlib_resources               6.5.2           pyhd8ed1ab_0             conda-forge
  ipykernel                         6.29.5          pyh3099207_0             conda-forge
  ipympl                            0.9.7           pyhd8ed1ab_1             conda-forge
  ipython                           9.3.0           pyhfa0c392_0             conda-forge
  ipython_genutils                  0.2.0           pyhd8ed1ab_2             conda-forge
  ipython_pygments_lexers           1.1.1           pyhd8ed1ab_0             conda-forge
  ipywidgets                        8.1.7           pyhd8ed1ab_0             conda-forge
  isoduration                       20.11.0         pyhd8ed1ab_1             conda-forge
  jedi                              0.19.2          pyhd8ed1ab_1             conda-forge
  jinja2                            3.1.6           pyhd8ed1ab_0             conda-forge
  joblib                            1.5.1           pyhd8ed1ab_0             conda-forge
  json5                             0.12.0          pyhd8ed1ab_0             conda-forge
  jsonpatch                         1.33            pyhd8ed1ab_1             conda-forge
  jsonpointer                       3.0.0           py312h7900ff3_1          conda-forge
  jsonschema                        4.24.0          pyhd8ed1ab_0             conda-forge
  jsonschema-specifications         2025.4.1        pyh29332c3_0             conda-forge
  jsonschema-with-format-nongpl     4.24.0          hd8ed1ab_0               conda-forge
  jupyter-lsp                       2.2.5           pyhe01879c_2             conda-forge
  jupyter-server-mathjax            0.2.6           pyhbbac1ac_2             conda-forge
  jupyter_client                    8.6.3           pyhd8ed1ab_1             conda-forge
  jupyter_core                      5.8.1           pyh31011fe_0             conda-forge
  jupyter_events                    0.12.0          pyh29332c3_0             conda-forge
  jupyter_server                    2.16.0          pyhe01879c_0             conda-forge
  jupyter_server_terminals          0.5.3           pyhd8ed1ab_1             conda-forge
  jupyterhub-base                   5.3.0           pyhda7c55b_0             conda-forge
  jupyterhub-singleuser             5.3.0           h4422900_0               conda-forge
  jupyterlab                        4.4.4           pyhd8ed1ab_0             conda-forge
  jupyterlab-git                    0.51.2          pyhd8ed1ab_0             conda-forge
  jupyterlab_pygments               0.3.0           pyhd8ed1ab_2             conda-forge
  jupyterlab_server                 2.27.3          pyhd8ed1ab_1             conda-forge
  jupyterlab_widgets                3.0.15          pyhd8ed1ab_0             conda-forge
  jxrlib                            1.1             hd590300_3               conda-forge
  kernel-headers_linux-64           3.10.0          he073ed8_18              conda-forge
  keyutils                          1.6.1           h166bdaf_0               conda-forge
  kiwisolver                        1.4.8           py312h84d6215_0          conda-forge
  krb5                              1.21.3          h659f571_0               conda-forge
  lazy-loader                       0.4             pyhd8ed1ab_2             conda-forge
  lcms2                             2.17            h717163a_0               conda-forge
  ld_impl_linux-64                  2.43            h712a8e2_5               conda-forge
  lerc                              4.0.0           h0aef613_1               conda-forge
  libabseil                         20250127.1      cxx17_hbbce691_0         conda-forge
  libaec                            1.1.4           h3f801dc_0               conda-forge
  libarchive                        3.8.1           gpl_h98cc613_100         conda-forge
  libarrow                          20.0.0          h1b9301b_8_cpu           conda-forge
  libarrow-acero                    20.0.0          hcb10f89_8_cpu           conda-forge
  libarrow-dataset                  20.0.0          hcb10f89_8_cpu           conda-forge
  libarrow-substrait                20.0.0          h1bed206_8_cpu           conda-forge
  libavif16                         1.3.0           h766b0b6_0               conda-forge
  libblas                           3.9.0           32_h59b9bed_openblas     conda-forge
  libbrotlicommon                   1.1.0           hb9d3cd8_3               conda-forge
  libbrotlidec                      1.1.0           hb9d3cd8_3               conda-forge
  libbrotlienc                      1.1.0           hb9d3cd8_3               conda-forge
  libcblas                          3.9.0           32_he106b2a_openblas     conda-forge
  libcrc32c                         1.1.2           h9c3ff4c_0               conda-forge
  libcurl                           8.14.1          h332b0f4_0               conda-forge
  libdeflate                        1.24            h86f0d12_0               conda-forge
  libedit                           3.1.20250104    pl5321h7949ede_0         conda-forge
  libev                             4.33            hd590300_2               conda-forge
  libevent                          2.1.12          hf998b51_1               conda-forge
  libexpat                          2.7.0           h5888daf_0               conda-forge
  libffi                            3.4.6           h2dba641_1               conda-forge
  libfreetype                       2.13.3          ha770c72_1               conda-forge
  libfreetype6                      2.13.3          h48d6fc4_1               conda-forge
  libgcc                            15.1.0          h767d61c_3               conda-forge
  libgcc-devel_linux-64             15.1.0          h4c094af_103             conda-forge
  libgcc-ng                         15.1.0          h69a702a_3               conda-forge
  libgfortran                       15.1.0          h69a702a_3               conda-forge
  libgfortran-ng                    15.1.0          h69a702a_3               conda-forge
  libgfortran5                      15.1.0          hcea5267_3               conda-forge
  libglib                           2.84.2          h3618099_0               conda-forge
  libgomp                           15.1.0          h767d61c_3               conda-forge
  libgoogle-cloud                   2.36.0          hc4361e1_1               conda-forge
  libgoogle-cloud-storage           2.36.0          h0121fbd_1               conda-forge
  libgrpc                           1.71.0          h8e591d7_1               conda-forge
  libhwy                            1.2.0           hf40a0c7_0               conda-forge
  libiconv                          1.18            h4ce23a2_1               conda-forge
  libjpeg-turbo                     3.1.0           hb9d3cd8_0               conda-forge
  libjxl                            0.11.1          h7b0646d_2               conda-forge
  liblapack                         3.9.0           32_h7ac8fdf_openblas     conda-forge
  liblapacke                        3.9.0           32_he2f377e_openblas     conda-forge
  liblzma                           5.8.1           hb9d3cd8_2               conda-forge
  libmamba                          2.3.0           h44402ff_1               conda-forge
  libmambapy                        2.3.0           py312hd15d01f_1          conda-forge
  libnghttp2                        1.64.0          h161d5f1_0               conda-forge
  libnsl                            2.0.1           hb9d3cd8_1               conda-forge
  libopenblas                       0.3.30          pthreads_h94d23a6_0      conda-forge
  libopentelemetry-cpp              1.21.0          hd1b1c89_0               conda-forge
  libopentelemetry-cpp-headers      1.21.0          ha770c72_0               conda-forge
  libparquet                        20.0.0          h081d1f1_8_cpu           conda-forge
  libpng                            1.6.49          h943b412_0               conda-forge
  libprotobuf                       5.29.3          h501fc15_1               conda-forge
  libre2-11                         2025.06.26      hba17884_0               conda-forge
  libsanitizer                      15.1.0          h97b714f_3               conda-forge
  libsodium                         1.0.20          h4ab18f5_0               conda-forge
  libsolv                           0.7.33          h7955e40_0               conda-forge
  libsqlite                         3.50.2          h6cd9bfd_0               conda-forge
  libssh2                           1.11.1          hcf80075_0               conda-forge
  libstdcxx                         15.1.0          h8f9b012_3               conda-forge
  libstdcxx-devel_linux-64          15.1.0          h4c094af_103             conda-forge
  libstdcxx-ng                      15.1.0          h4852527_3               conda-forge
  libthrift                         0.21.0          h0e7cc3e_0               conda-forge
  libtiff                           4.7.0           hf01ce69_5               conda-forge
  libutf8proc                       2.10.0          h202a827_0               conda-forge
  libuuid                           2.38.1          h0b41bf4_0               conda-forge
  libwebp-base                      1.5.0           h851e524_0               conda-forge
  libxcb                            1.17.0          h8a09558_0               conda-forge
  libxcrypt                         4.4.36          hd590300_1               conda-forge
  libxml2                           2.13.8          h4bc477f_0               conda-forge
  libzlib                           1.3.1           hb9d3cd8_2               conda-forge
  libzopfli                         1.0.3           h9c3ff4c_0               conda-forge
  llvmlite                          0.44.0          py312h374181b_1          conda-forge
  locket                            1.0.0           pyhd8ed1ab_0             conda-forge
  lz4                               4.4.4           py312hf0f0c11_0          conda-forge
  lz4-c                             1.10.0          h5888daf_1               conda-forge
  lzo                               2.10            hd590300_1001            conda-forge
  make                              4.4.1           hb9d3cd8_2               conda-forge
  mako                              1.3.10          pyhd8ed1ab_0             conda-forge
  mamba                             2.3.0           h233bd08_1               conda-forge
  markupsafe                        3.0.2           py312h178313f_1          conda-forge
  matplotlib-base                   3.10.3          py312hd3ec401_0          conda-forge
  matplotlib-inline                 0.1.7           pyhd8ed1ab_1             conda-forge
  menuinst                          2.3.0           py312h7900ff3_0          conda-forge
  mistune                           3.1.3           pyh29332c3_0             conda-forge
  mpc                               1.3.1           h24ddda3_1               conda-forge
  mpfr                              4.2.1           h90cbb55_3               conda-forge
  mpmath                            1.3.0           pyhd8ed1ab_1             conda-forge
  msgpack-python                    1.1.1           py312h68727a3_0          conda-forge
  munkres                           1.1.4           pyhd8ed1ab_1             conda-forge
  narwhals                          1.44.0          pyhe01879c_0             conda-forge
  nbclassic                         1.3.1           pyhe01879c_0             conda-forge
  nbclient                          0.10.2          pyhd8ed1ab_0             conda-forge
  nbconvert-core                    7.16.6          pyh29332c3_0             conda-forge
  nbdime                            4.0.2           pyhd8ed1ab_1             conda-forge
  nbformat                          5.10.4          pyhd8ed1ab_1             conda-forge
  ncurses                           6.5             h2d0b736_3               conda-forge
  nest-asyncio                      1.6.0           pyhd8ed1ab_1             conda-forge
  networkx                          3.5             pyhe01879c_0             conda-forge
  nlohmann_json                     3.11.3          he02047a_1               conda-forge
  nomkl                             1.0             h5ca1d4c_0               conda-forge
  notebook                          7.4.3           pyhd8ed1ab_0             conda-forge
  notebook-shim                     0.2.4           pyhd8ed1ab_1             conda-forge
  numba                             0.61.2          py312h7bcfee6_1          conda-forge
  numexpr                           2.10.2          py312h6a710ac_100        conda-forge
  numpy                             2.2.6           py312h72c5963_0          conda-forge
  oauthlib                          3.3.1           pyhd8ed1ab_0             conda-forge
  openblas                          0.3.30          pthreads_h6ec200e_0      conda-forge
  openjpeg                          2.5.3           h5fbd93e_0               conda-forge
  openpyxl                          3.1.5           py312h710cb58_1          conda-forge
  openssl                           3.5.0           h7b32b05_1               conda-forge
  orc                               2.1.2           h17f744e_0               conda-forge
  overrides                         7.7.0           pyhd8ed1ab_1             conda-forge
  packaging                         25.0            pyh29332c3_1             conda-forge
  pamela                            1.2.0           pyhd8ed1ab_1             conda-forge
  pandas                            2.2.3           py312hf9745cd_3          conda-forge
  pandocfilters                     1.5.0           pyhd8ed1ab_0             conda-forge
  pango                             1.56.3          h9ac818e_1               conda-forge
  parso                             0.8.4           pyhd8ed1ab_1             conda-forge
  partd                             1.4.2           pyhd8ed1ab_0             conda-forge
  patsy                             1.0.1           pyhd8ed1ab_1             conda-forge
  pcre2                             10.45           hc749103_0               conda-forge
  pexpect                           4.9.0           pyhd8ed1ab_1             conda-forge
  pickleshare                       0.7.5           pyhd8ed1ab_1004          conda-forge
  pillow                            11.2.1          py312h80c1187_0          conda-forge
  pip                               25.1.1          pyh8b19718_0             conda-forge
  pixman                            0.46.2          h29eaf8c_0               conda-forge
  pkgutil-resolve-name              1.3.10          pyhd8ed1ab_2             conda-forge
  platformdirs                      4.3.8           pyhe01879c_0             conda-forge
  pluggy                            1.6.0           pyhd8ed1ab_0             conda-forge
  prometheus-cpp                    1.3.0           ha5d0236_0               conda-forge
  prometheus_client                 0.22.1          pyhd8ed1ab_0             conda-forge
  prompt-toolkit                    3.0.51          pyha770c72_0             conda-forge
  protobuf                          5.29.3          py312h0f4f066_0          conda-forge
  psutil                            7.0.0           py312h66e93f0_0          conda-forge
  pthread-stubs                     0.4             hb9d3cd8_1002            conda-forge
  ptyprocess                        0.7.0           pyhd8ed1ab_1             conda-forge
  pure_eval                         0.2.3           pyhd8ed1ab_1             conda-forge
  py-cpuinfo                        9.0.0           pyhd8ed1ab_1             conda-forge
  pyarrow                           20.0.0          py312h7900ff3_0          conda-forge
  pyarrow-core                      20.0.0          py312h01725c0_0_cpu      conda-forge
  pybind11-abi                      4               hd8ed1ab_3               conda-forge
  pycosat                           0.6.6           py312h66e93f0_2          conda-forge
  pycparser                         2.22            pyh29332c3_1             conda-forge
  pydantic                          2.11.7          pyh3cfb1c2_0             conda-forge
  pydantic-core                     2.33.2          py312h680f630_0          conda-forge
  pygments                          2.19.2          pyhd8ed1ab_0             conda-forge
  pyjwt                             2.10.1          pyhd8ed1ab_0             conda-forge
  pyparsing                         3.2.3           pyhd8ed1ab_1             conda-forge
  pysocks                           1.7.1           pyha55dd90_7             conda-forge
  pytables                          3.10.2          py312h09a4e84_6          conda-forge
  python                            3.12.11         h9e4cc4f_0_cpython       conda-forge
  python-dateutil                   2.9.0.post0     pyhe01879c_2             conda-forge
  python-fastjsonschema             2.21.1          pyhd8ed1ab_0             conda-forge
  python-json-logger                2.0.7           pyhd8ed1ab_0             conda-forge
  python-tzdata                     2025.2          pyhd8ed1ab_0             conda-forge
  python_abi                        3.12            7_cp312                  conda-forge
  pytz                              2025.2          pyhd8ed1ab_0             conda-forge
  pywavelets                        1.8.0           py312hc0a28a1_0          conda-forge
  pyyaml                            6.0.2           py312h178313f_2          conda-forge
  pyzmq                             27.0.0          py312hbf22597_0          conda-forge
  qhull                             2020.2          h434a139_5               conda-forge
  r-askpass                         1.2.1           r44h2b5f3a1_0            conda-forge
  r-base                            4.4.3           h85845a0_2               conda-forge
  r-base64enc                       0.1_3           r44hb1dbf0f_1007         conda-forge
  r-bitops                          1.0_9           r44h2b5f3a1_0            conda-forge
  r-blob                            1.2.4           r44hc72bb7e_2            conda-forge
  r-cli                             3.6.5           r44h93ab643_0            conda-forge
  r-codetools                       0.2_20          r44hc72bb7e_1            conda-forge
  r-colorspace                      2.1_1           r44hdb488b9_0            conda-forge
  r-config                          0.3.2           r44hc72bb7e_1            conda-forge
  r-crayon                          1.5.3           r44hc72bb7e_1            conda-forge
  r-curl                            6.2.2           r44h2700575_0            conda-forge
  r-dbi                             1.2.3           r44hc72bb7e_1            conda-forge
  r-dbplyr                          2.5.0           r44hc72bb7e_1            conda-forge
  r-digest                          0.6.37          r44h0d4f4ea_0            conda-forge
  r-dplyr                           1.1.4           r44h0d4f4ea_1            conda-forge
  r-ellipsis                        0.3.2           r44hb1dbf0f_3            conda-forge
  r-evaluate                        1.0.4           r44hc72bb7e_0            conda-forge
  r-fansi                           1.0.6           r44hb1dbf0f_1            conda-forge
  r-farver                          2.1.2           r44ha18555a_1            conda-forge
  r-fastmap                         1.2.0           r44ha18555a_1            conda-forge
  r-generics                        0.1.4           r44hc72bb7e_0            conda-forge
  r-ggplot2                         3.5.2           r44hc72bb7e_0            conda-forge
  r-globals                         0.18.0          r44hc72bb7e_0            conda-forge
  r-glue                            1.8.0           r44h2b5f3a1_0            conda-forge
  r-gtable                          0.3.6           r44hc72bb7e_0            conda-forge
  r-htmltools                       0.5.8.1         r44ha18555a_1            conda-forge
  r-httr                            1.4.7           r44hc72bb7e_1            conda-forge
  r-irdisplay                       1.1             r44hd8ed1ab_3            conda-forge
  r-irkernel                        1.3.2           r44h785f33e_2            conda-forge
  r-isoband                         0.2.7           r44ha18555a_3            conda-forge
  r-jsonlite                        2.0.0           r44h2b5f3a1_0            conda-forge
  r-labeling                        0.4.3           r44hc72bb7e_1            conda-forge
  r-lattice                         0.22_7          r44h2b5f3a1_0            conda-forge
  r-lifecycle                       1.0.4           r44hc72bb7e_1            conda-forge
  r-magrittr                        2.0.3           r44hb1dbf0f_3            conda-forge
  r-mass                            7.3_64          r44h2b5f3a1_0            conda-forge
  r-matrix                          1.7_3           r44h2ae2be5_0            conda-forge
  r-mgcv                            1.9_3           r44h2ae2be5_0            conda-forge
  r-mime                            0.13            r44h2b5f3a1_0            conda-forge
  r-munsell                         0.5.1           r44hc72bb7e_1            conda-forge
  r-nlme                            3.1_168         r44hb67ce94_0            conda-forge
  r-openssl                         2.3.3           r44he8289e2_0            conda-forge
  r-pbdzmq                          0.3_14          r44h549f438_0            conda-forge
  r-pillar                          1.10.2          r44hc72bb7e_0            conda-forge
  r-pkgconfig                       2.0.3           r44hc72bb7e_4            conda-forge
  r-purrr                           1.0.4           r44h2b5f3a1_0            conda-forge
  r-r6                              2.6.1           r44hc72bb7e_0            conda-forge
  r-rcolorbrewer                    1.1_3           r44h785f33e_3            conda-forge
  r-rcurl                           1.98_1.16       r44he8228da_1            conda-forge
  r-repr                            1.1.7           r44h785f33e_1            conda-forge
  r-rlang                           1.1.6           r44h93ab643_0            conda-forge
  r-rstudioapi                      0.17.1          r44hc72bb7e_0            conda-forge
  r-scales                          1.4.0           r44hc72bb7e_0            conda-forge
  r-sparklyr                        1.9.0           r44hc72bb7e_0            conda-forge
  r-stringi                         1.8.7           r44h3c328a7_0            conda-forge
  r-stringr                         1.5.1           r44h785f33e_1            conda-forge
  r-sys                             3.4.3           r44h2b5f3a1_0            conda-forge
  r-tibble                          3.3.0           r44h2b5f3a1_0            conda-forge
  r-tidyr                           1.3.1           r44h0d4f4ea_1            conda-forge
  r-tidyselect                      1.2.1           r44hc72bb7e_1            conda-forge
  r-utf8                            1.2.6           r44h2b5f3a1_0            conda-forge
  r-uuid                            1.2_1           r44hdb488b9_0            conda-forge
  r-vctrs                           0.6.5           r44h0d4f4ea_1            conda-forge
  r-viridislite                     0.4.2           r44hc72bb7e_2            conda-forge
  r-withr                           3.0.2           r44hc72bb7e_0            conda-forge
  r-xml2                            1.3.8           r44h1bb2df6_0            conda-forge
  r-yaml                            2.3.10          r44hdb488b9_0            conda-forge
  rav1e                             0.7.1           h8fae777_3               conda-forge
  re2                               2025.06.26      h9925aae_0               conda-forge
  readline                          8.2             h8c095d6_2               conda-forge
  referencing                       0.36.2          pyh29332c3_0             conda-forge
  reproc                            14.2.5.post0    hb9d3cd8_0               conda-forge
  reproc-cpp                        14.2.5.post0    h5888daf_0               conda-forge
  requests                          2.32.4          pyhd8ed1ab_0             conda-forge
  rfc3339-validator                 0.1.4           pyhd8ed1ab_1             conda-forge
  rfc3986-validator                 0.1.1           pyh9f0ad1d_0             conda-forge
  rpds-py                           0.25.1          py312h680f630_0          conda-forge
  ruamel.yaml                       0.18.14         py312h66e93f0_0          conda-forge
  ruamel.yaml.clib                  0.2.8           py312h66e93f0_1          conda-forge
  s2n                               1.5.21          h7ab7c64_0               conda-forge
  scikit-image                      0.25.2          py312hf9745cd_1          conda-forge
  scikit-learn                      1.7.0           py312h7a48858_1          conda-forge
  scipy                             1.16.0          py312hf734454_0          conda-forge
  seaborn                           0.13.2          hd8ed1ab_3               conda-forge
  seaborn-base                      0.13.2          pyhd8ed1ab_3             conda-forge
  sed                               4.9             h6688a6e_0               conda-forge
  send2trash                        1.8.3           pyh0d859eb_1             conda-forge
  setuptools                        80.9.0          pyhff2d567_0             conda-forge
  simdjson                          3.13.0          h84d6215_0               conda-forge
  six                               1.17.0          pyhd8ed1ab_0             conda-forge
  smmap                             5.0.2           pyhd8ed1ab_0             conda-forge
  snappy                            1.2.1           h8bd8927_1               conda-forge
  sniffio                           1.3.1           pyhd8ed1ab_1             conda-forge
  sortedcontainers                  2.4.0           pyhd8ed1ab_1             conda-forge
  soupsieve                         2.7             pyhd8ed1ab_0             conda-forge
  sqlalchemy                        2.0.41          py312h66e93f0_0          conda-forge
  stack_data                        0.6.3           pyhd8ed1ab_1             conda-forge
  statsmodels                       0.14.4          py312hc0a28a1_0          conda-forge
  svt-av1                           3.0.2           h5888daf_0               conda-forge
  sympy                             1.14.0          pyh2585a3b_105           conda-forge
  sysroot_linux-64                  2.17            h0157908_18              conda-forge
  tblib                             3.1.0           pyhd8ed1ab_0             conda-forge
  terminado                         0.18.1          pyh0d859eb_0             conda-forge
  threadpoolctl                     3.6.0           pyhecae5ae_0             conda-forge
  tifffile                          2025.6.11       pyhd8ed1ab_0             conda-forge
  tinycss2                          1.4.0           pyhd8ed1ab_0             conda-forge
  tk                                8.6.13          noxft_hd72426e_102       conda-forge
  tktable                           2.10            h8d826fa_7               conda-forge
  tomli                             2.2.1           pyhd8ed1ab_1             conda-forge
  toolz                             1.0.0           pyhd8ed1ab_1             conda-forge
  tornado                           6.5.1           py312h66e93f0_0          conda-forge
  tqdm                              4.67.1          pyhd8ed1ab_1             conda-forge
  traitlets                         5.14.3          pyhd8ed1ab_1             conda-forge
  truststore                        0.10.1          pyh29332c3_0             conda-forge
  types-python-dateutil             2.9.0.20250516  pyhd8ed1ab_0             conda-forge
  typing-extensions                 4.14.0          h32cad80_0               conda-forge
  typing-inspection                 0.4.1           pyhd8ed1ab_0             conda-forge
  typing_extensions                 4.14.0          pyhe01879c_0             conda-forge
  typing_utils                      0.1.0           pyhd8ed1ab_1             conda-forge
  tzdata                            2025b           h78e105d_0               conda-forge
  unicodedata2                      16.0.0          py312h66e93f0_0          conda-forge
  uri-template                      1.3.0           pyhd8ed1ab_1             conda-forge
  urllib3                           2.5.0           pyhd8ed1ab_0             conda-forge
  wcwidth                           0.2.13          pyhd8ed1ab_1             conda-forge
  webcolors                         24.11.1         pyhd8ed1ab_0             conda-forge
  webencodings                      0.5.1           pyhd8ed1ab_3             conda-forge
  websocket-client                  1.8.0           pyhd8ed1ab_1             conda-forge
  wheel                             0.45.1          pyhd8ed1ab_1             conda-forge
  widgetsnbextension                4.0.14          pyhd8ed1ab_0             conda-forge
  xlrd                              2.0.1           pyhd8ed1ab_3             conda-forge
  xorg-libice                       1.1.2           hb9d3cd8_0               conda-forge
  xorg-libsm                        1.2.6           he73a12e_0               conda-forge
  xorg-libx11                       1.8.12          h4f16b4b_0               conda-forge
  xorg-libxau                       1.0.12          hb9d3cd8_0               conda-forge
  xorg-libxdmcp                     1.1.5           hb9d3cd8_0               conda-forge
  xorg-libxext                      1.3.6           hb9d3cd8_0               conda-forge
  xorg-libxrender                   0.9.12          hb9d3cd8_0               conda-forge
  xorg-libxt                        1.3.1           hb9d3cd8_0               conda-forge
  xyzservices                       2025.4.0        pyhd8ed1ab_0             conda-forge
  yaml                              0.2.5           h7f98852_2               conda-forge
  yaml-cpp                          0.8.0           h3f2d84a_0               conda-forge
  zeromq                            4.3.5           h3b0a872_7               conda-forge
  zfp                               1.0.1           h5888daf_2               conda-forge
  zict                              3.0.0           pyhd8ed1ab_1             conda-forge
  zipp                              3.23.0          pyhd8ed1ab_0             conda-forge
  zlib                              1.3.1           hb9d3cd8_2               conda-forge
  zlib-ng                           2.2.4           h7955e40_0               conda-forge
  zstandard                         0.23.0          py312h66e93f0_2          conda-forge
  zstd                              1.5.7           hb8e6e7a_2               conda-forge
```

## Apt Packages

`apt list --installed`:

```text
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
adduser/now 3.137ubuntu1 all [installed,local]
apt/now 2.8.3 amd64 [installed,local]
base-files/now 13ubuntu10.2 amd64 [installed,local]
base-passwd/now 3.6.3build1 amd64 [installed,local]
bash/now 5.2.21-2ubuntu4 amd64 [installed,local]
binutils-common/now 2.42-4ubuntu2.5 amd64 [installed,local]
binutils-x86-64-linux-gnu/now 2.42-4ubuntu2.5 amd64 [installed,local]
binutils/now 2.42-4ubuntu2.5 amd64 [installed,local]
bsdutils/now 1:2.39.3-9ubuntu6.2 amd64 [installed,local]
build-essential/now 12.10ubuntu1 amd64 [installed,local]
bzip2/now 1.0.8-5.1build0.1 amd64 [installed,local]
ca-certificates-java/now 20240118 all [installed,local]
ca-certificates/now 20240203 all [installed,local]
cm-super-minimal/now 0.3.4-17 all [installed,local]
cm-super/now 0.3.4-17 all [installed,local]
coreutils/now 9.4-3ubuntu6 amd64 [installed,local]
cpp-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
cpp-13/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
cpp-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
cpp/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
curl/now 8.5.0-2ubuntu10.6 amd64 [installed,local]
dash/now 0.5.12-6ubuntu5 amd64 [installed,local]
debconf/now 1.5.86ubuntu1 all [installed,local]
debianutils/now 5.17build1 amd64 [installed,local]
diffutils/now 1:3.10-1build1 amd64 [installed,local]
dpkg-dev/now 1.22.6ubuntu6.1 all [installed,local]
dpkg/now 1.22.6ubuntu6.1 amd64 [installed,local]
dvipng/now 1.15-1.1 amd64 [installed,local]
e2fsprogs/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
ffmpeg/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
findutils/now 4.9.0-5build1 amd64 [installed,local]
fontconfig-config/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
fontconfig/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
fonts-dejavu-core/now 2.37-8 all [installed,local]
fonts-dejavu-extra/now 2.37-8 all [installed,local]
fonts-dejavu-mono/now 2.37-8 all [installed,local]
fonts-dejavu/now 2.37-8 all [installed,local]
fonts-liberation/now 1:2.1.5-3 all [installed,local]
fonts-lmodern/now 2.005-1 all [installed,local]
fonts-urw-base35/now 20200910-8 all [installed,local]
g++-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
g++-13/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
g++-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
g++/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc-13-base/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
gcc-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
gcc-13/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
gcc-14-base/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
gcc-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gfortran-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
gfortran-13/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
gfortran-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gfortran/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
ghostscript/now 10.02.1~dfsg1-0ubuntu7.6 amd64 [installed,local]
git-man/now 1:2.43.0-1ubuntu7.2 all [installed,local]
git/now 1:2.43.0-1ubuntu7.2 amd64 [installed,local]
gpgv/now 2.4.4-2ubuntu17.2 amd64 [installed,local]
grep/now 3.11-4build1 amd64 [installed,local]
gzip/now 1.12-1ubuntu3 amd64 [installed,local]
hostname/now 3.23+nmu2ubuntu2 amd64 [installed,local]
init-system-helpers/now 1.66ubuntu1 all [installed,local]
java-common/now 0.75+exp1 all [installed,local]
less/now 590-2ubuntu2.1 amd64 [installed,local]
libacl1/now 2.3.2-1build1.1 amd64 [installed,local]
libaom3/now 3.8.2-2ubuntu0.1 amd64 [installed,local]
libapache-pom-java/now 29-2 all [installed,local]
libapparmor1/now 4.0.1really4.0.1-0ubuntu0.24.04.4 amd64 [installed,local]
libapt-pkg6.0t64/now 2.8.3 amd64 [installed,local]
libasan8/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libasound2-data/now 1.2.11-1ubuntu0.1 all [installed,local]
libasound2t64/now 1.2.11-1ubuntu0.1 amd64 [installed,local]
libass9/now 1:0.17.1-2build1 amd64 [installed,local]
libassuan0/now 2.5.6-1build1 amd64 [installed,local]
libasyncns0/now 0.8-6build4 amd64 [installed,local]
libatomic1/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libattr1/now 1:2.5.2-1build1.1 amd64 [installed,local]
libaudit-common/now 1:3.1.2-2.1build1.1 all [installed,local]
libaudit1/now 1:3.1.2-2.1build1.1 amd64 [installed,local]
libavahi-client3/now 0.8-13ubuntu6 amd64 [installed,local]
libavahi-common-data/now 0.8-13ubuntu6 amd64 [installed,local]
libavahi-common3/now 0.8-13ubuntu6 amd64 [installed,local]
libavc1394-0/now 0.5.4-5build3 amd64 [installed,local]
libavcodec60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavdevice60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavfilter9/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavformat60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavutil58/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libbinutils/now 2.42-4ubuntu2.5 amd64 [installed,local]
libblas3/now 3.12.0-3build1.1 amd64 [installed,local]
libblkid1/now 2.39.3-9ubuntu6.2 amd64 [installed,local]
libbluray2/now 1:1.3.4-1build1 amd64 [installed,local]
libbrotli1/now 1.1.0-2build2 amd64 [installed,local]
libbs2b0/now 3.1.0+dfsg-7build1 amd64 [installed,local]
libbsd0/now 0.12.1-1build1.1 amd64 [installed,local]
libbz2-1.0/now 1.0.8-5.1build0.1 amd64 [installed,local]
libc-bin/now 2.39-0ubuntu8.4 amd64 [installed,local]
libc-dev-bin/now 2.39-0ubuntu8.4 amd64 [installed,local]
libc6-dev/now 2.39-0ubuntu8.4 amd64 [installed,local]
libc6/now 2.39-0ubuntu8.4 amd64 [installed,local]
libcaca0/now 0.99.beta20-4build2 amd64 [installed,local]
libcairo-gobject2/now 1.18.0-3build1 amd64 [installed,local]
libcairo2/now 1.18.0-3build1 amd64 [installed,local]
libcap-ng0/now 0.8.4-2build2 amd64 [installed,local]
libcap2/now 1:2.66-5ubuntu2.2 amd64 [installed,local]
libcbor0.10/now 0.10.2-1.2ubuntu2 amd64 [installed,local]
libcc1-0/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libcdio-cdda2t64/now 10.2+2.0.1-1.1build2 amd64 [installed,local]
libcdio-paranoia2t64/now 10.2+2.0.1-1.1build2 amd64 [installed,local]
libcdio19t64/now 2.1.0-4.1ubuntu1.2 amd64 [installed,local]
libchromaprint1/now 1.5.1-5 amd64 [installed,local]
libcjson1/now 1.7.17-1 amd64 [installed,local]
libcodec2-1.2/now 1.2.0-2build1 amd64 [installed,local]
libcom-err2/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libcommons-logging-java/now 1.3.0-1ubuntu1 all [installed,local]
libcommons-parent-java/now 56-1 all [installed,local]
libcrypt-dev/now 1:4.4.36-4build1 amd64 [installed,local]
libcrypt1/now 1:4.4.36-4build1 amd64 [installed,local]
libctf-nobfd0/now 2.42-4ubuntu2.5 amd64 [installed,local]
libctf0/now 2.42-4ubuntu2.5 amd64 [installed,local]
libcups2t64/now 2.4.7-1.2ubuntu7.3 amd64 [installed,local]
libcurl3t64-gnutls/now 8.5.0-2ubuntu10.6 amd64 [installed,local]
libcurl4t64/now 8.5.0-2ubuntu10.6 amd64 [installed,local]
libdatrie1/now 0.2.13-3build1 amd64 [installed,local]
libdav1d7/now 1.4.1-1build1 amd64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-7 amd64 [installed,local]
libdbus-1-3/now 1.14.10-4ubuntu4.1 amd64 [installed,local]
libdc1394-25/now 2.2.6-4build1 amd64 [installed,local]
libde265-0/now 1.0.15-1build3 amd64 [installed,local]
libdebconfclient0/now 0.271ubuntu3 amd64 [installed,local]
libdecor-0-0/now 0.2.2-1build2 amd64 [installed,local]
libdeflate0/now 1.19-1build1.1 amd64 [installed,local]
libdpkg-perl/now 1.22.6ubuntu6.1 all [installed,local]
libdrm-amdgpu1/now 2.4.122-1~ubuntu0.24.04.1 amd64 [installed,local]
libdrm-common/now 2.4.122-1~ubuntu0.24.04.1 all [installed,local]
libdrm-intel1/now 2.4.122-1~ubuntu0.24.04.1 amd64 [installed,local]
libdrm-radeon1/now 2.4.122-1~ubuntu0.24.04.1 amd64 [installed,local]
libdrm2/now 2.4.122-1~ubuntu0.24.04.1 amd64 [installed,local]
libedit2/now 3.1-20230828-1build1 amd64 [installed,local]
libelf1t64/now 0.190-1.1ubuntu0.1 amd64 [installed,local]
liberror-perl/now 0.17029-2 all [installed,local]
libexpat1/now 2.6.1-2ubuntu0.3 amd64 [installed,local]
libext2fs2t64/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libffi8/now 3.4.6-1build1 amd64 [installed,local]
libfftw3-double3/now 3.3.10-1ubuntu3 amd64 [installed,local]
libfido2-1/now 1.14.0-1build3 amd64 [installed,local]
libflac12t64/now 1.4.3+ds-2.1ubuntu2 amd64 [installed,local]
libflite1/now 2.2-6build3 amd64 [installed,local]
libfontbox-java/now 1:1.8.16-5 all [installed,local]
libfontconfig1/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
libfontenc1/now 1:1.1.8-1build1 amd64 [installed,local]
libfreetype6/now 2.13.2+dfsg-1build3 amd64 [installed,local]
libfribidi0/now 1.0.13-3build1 amd64 [installed,local]
libgbm1/now 24.2.8-1ubuntu1~24.04.1 amd64 [installed,local]
libgcc-13-dev/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
libgcc-s1/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libgcrypt20/now 1.10.3-2build1 amd64 [installed,local]
libgd3/now 2.3.3-9ubuntu5 amd64 [installed,local]
libgdbm-compat4t64/now 1.23-5.1build1 amd64 [installed,local]
libgdbm6t64/now 1.23-5.1build1 amd64 [installed,local]
libgdk-pixbuf-2.0-0/now 2.42.10+dfsg-3ubuntu3.1 amd64 [installed,local]
libgdk-pixbuf2.0-common/now 2.42.10+dfsg-3ubuntu3.1 all [installed,local]
libgfortran-13-dev/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
libgfortran5/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libgl1-mesa-dri/now 24.2.8-1ubuntu1~24.04.1 amd64 [installed,local]
libgl1/now 1.7.0-1build1 amd64 [installed,local]
libglapi-mesa/now 24.2.8-1ubuntu1~24.04.1 amd64 [installed,local]
libglib2.0-0t64/now 2.80.0-6ubuntu3.4 amd64 [installed,local]
libglvnd0/now 1.7.0-1build1 amd64 [installed,local]
libglx-mesa0/now 24.2.8-1ubuntu1~24.04.1 amd64 [installed,local]
libglx0/now 1.7.0-1build1 amd64 [installed,local]
libgme0/now 0.6.3-7build1 amd64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-2ubuntu6.1 amd64 [installed,local]
libgnutls30t64/now 3.8.3-1.1ubuntu3.3 amd64 [installed,local]
libgomp1/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libgpg-error0/now 1.47-3build2.1 amd64 [installed,local]
libgprofng0/now 2.42-4ubuntu2.5 amd64 [installed,local]
libgraphite2-3/now 1.3.14-2build1 amd64 [installed,local]
libgs-common/now 10.02.1~dfsg1-0ubuntu7.6 all [installed,local]
libgs10-common/now 10.02.1~dfsg1-0ubuntu7.6 all [installed,local]
libgs10/now 10.02.1~dfsg1-0ubuntu7.6 amd64 [installed,local]
libgsm1/now 1.0.22-1build1 amd64 [installed,local]
libgssapi-krb5-2/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libharfbuzz0b/now 8.3.0-2build2 amd64 [installed,local]
libheif-plugin-aomdec/now 1.17.6-1ubuntu4.1 amd64 [installed,local]
libheif-plugin-libde265/now 1.17.6-1ubuntu4.1 amd64 [installed,local]
libheif1/now 1.17.6-1ubuntu4.1 amd64 [installed,local]
libhogweed6t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libhwasan0/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libhwy1t64/now 1.0.7-8.1build1 amd64 [installed,local]
libice6/now 2:1.0.10-1build3 amd64 [installed,local]
libicu74/now 74.2-1ubuntu3.1 amd64 [installed,local]
libidn12/now 1.42-1build1 amd64 [installed,local]
libidn2-0/now 2.3.7-2build1.1 amd64 [installed,local]
libiec61883-0/now 1.2.0-6build1 amd64 [installed,local]
libijs-0.35/now 0.35-15.1build1 amd64 [installed,local]
libisl23/now 0.26-3build1.1 amd64 [installed,local]
libitm1/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libjack-jackd2-0/now 1.9.21~dfsg-3ubuntu3 amd64 [installed,local]
libjansson4/now 2.14-2build2 amd64 [installed,local]
libjbig0/now 2.1-6.1ubuntu2 amd64 [installed,local]
libjbig2dec0/now 0.20-1build3 amd64 [installed,local]
libjpeg-turbo8/now 2.1.5-2ubuntu2 amd64 [installed,local]
libjpeg8/now 8c-2ubuntu11 amd64 [installed,local]
libjxl0.7/now 0.7.0-10.2ubuntu6 amd64 [installed,local]
libk5crypto3/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libkeyutils1/now 1.6.3-3build1 amd64 [installed,local]
libkpathsea6/now 2023.20230311.66589-9build3 amd64 [installed,local]
libkrb5-3/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libkrb5support0/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
liblapack3/now 3.12.0-3build1.1 amd64 [installed,local]
liblcms2-2/now 2.14-2build1 amd64 [installed,local]
libldap2/now 2.6.7+dfsg-1~exp1ubuntu8.2 amd64 [installed,local]
liblerc4/now 4.0.0+ds-4ubuntu2 amd64 [installed,local]
liblilv-0-0/now 0.24.22-1build1 amd64 [installed,local]
libllvm19/now 1:19.1.1-1ubuntu1~24.04.2 amd64 [installed,local]
liblsan0/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
liblua5.4-0/now 5.4.6-3build2 amd64 [installed,local]
liblz4-1/now 1.9.4-1build1.1 amd64 [installed,local]
liblzma5/now 5.6.1+really5.4.5-1ubuntu0.2 amd64 [installed,local]
libmbedcrypto7t64/now 2.28.8-1 amd64 [installed,local]
libmd0/now 1.1.0-2build1.1 amd64 [installed,local]
libmount1/now 2.39.3-9ubuntu6.2 amd64 [installed,local]
libmp3lame0/now 3.100-6build1 amd64 [installed,local]
libmpc3/now 1.3.1-1build1.1 amd64 [installed,local]
libmpfr6/now 4.2.1-1build1.1 amd64 [installed,local]
libmpg123-0t64/now 1.32.5-1ubuntu1.1 amd64 [installed,local]
libmysofa1/now 1.3.2+dfsg-2ubuntu2 amd64 [installed,local]
libncursesw6/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
libnettle8t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libnghttp2-14/now 1.59.0-1ubuntu0.2 amd64 [installed,local]
libnorm1t64/now 1.5.9+dfsg-3.1build1 amd64 [installed,local]
libnpth0t64/now 1.6-3.1build1 amd64 [installed,local]
libnspr4/now 2:4.35-1.1build1 amd64 [installed,local]
libnss3/now 2:3.98-1build1 amd64 [installed,local]
libnuma1/now 2.0.18-1build1 amd64 [installed,local]
libogg0/now 1.3.5-3build1 amd64 [installed,local]
libopenal-data/now 1:1.23.1-4build1 all [installed,local]
libopenal1/now 1:1.23.1-4build1 amd64 [installed,local]
libopenjp2-7/now 2.5.0-2ubuntu0.3 amd64 [installed,local]
libopenmpt0t64/now 0.7.3-1.1build3 amd64 [installed,local]
libopus0/now 1.4-1build1 amd64 [installed,local]
libp11-kit0/now 0.25.3-4ubuntu2.1 amd64 [installed,local]
libpam-modules-bin/now 1.5.3-5ubuntu5.4 amd64 [installed,local]
libpam-modules/now 1.5.3-5ubuntu5.4 amd64 [installed,local]
libpam-runtime/now 1.5.3-5ubuntu5.4 all [installed,local]
libpam0g/now 1.5.3-5ubuntu5.4 amd64 [installed,local]
libpango-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangocairo-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangoft2-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpaper-utils/now 1.1.29build1 amd64 [installed,local]
libpaper1/now 1.1.29build1 amd64 [installed,local]
libpciaccess0/now 0.17-3ubuntu0.24.04.1 amd64 [installed,local]
libpcre2-8-0/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpcsclite1/now 2.0.3-1build1 amd64 [installed,local]
libpdfbox-java/now 1:1.8.16-5 all [installed,local]
libperl5.38t64/now 5.38.2-3.2ubuntu0.1 amd64 [installed,local]
libpgm-5.3-0t64/now 5.3.128~dfsg-2.1build1 amd64 [installed,local]
libpixman-1-0/now 0.42.2-1build1 amd64 [installed,local]
libplacebo338/now 6.338.2-2build1 amd64 [installed,local]
libpng16-16t64/now 1.6.43-5build1 amd64 [installed,local]
libpocketsphinx3/now 0.8.0+real5prealpha+1-15ubuntu5 amd64 [installed,local]
libpostproc57/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libpotrace0/now 1.16-2build1 amd64 [installed,local]
libproc2-0/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
libpsl5t64/now 0.21.2-1.1build1 amd64 [installed,local]
libptexenc1/now 2023.20230311.66589-9build3 amd64 [installed,local]
libpulse0/now 1:16.1+dfsg1-2ubuntu10.1 amd64 [installed,local]
libpython3-stdlib/now 3.12.3-0ubuntu2 amd64 [installed,local]
libpython3.12-minimal/now 3.12.3-1ubuntu0.7 amd64 [installed,local]
libpython3.12-stdlib/now 3.12.3-1ubuntu0.7 amd64 [installed,local]
libquadmath0/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
librabbitmq4/now 0.11.0-1build2 amd64 [installed,local]
librav1e0/now 0.7.1-2 amd64 [installed,local]
libraw1394-11/now 2.1.2-2build3 amd64 [installed,local]
libreadline8t64/now 8.2-4build1 amd64 [installed,local]
librist4/now 0.2.10+dfsg-2 amd64 [installed,local]
librsvg2-2/now 2.58.0+dfsg-1build1 amd64 [installed,local]
librtmp1/now 2.4+20151223.gitfa8646d.1-2build7 amd64 [installed,local]
librubberband2/now 3.3.0+dfsg-2build1 amd64 [installed,local]
libsamplerate0/now 0.2.2-4build1 amd64 [installed,local]
libsasl2-2/now 2.1.28+dfsg1-5ubuntu3.1 amd64 [installed,local]
libsasl2-modules-db/now 2.1.28+dfsg1-5ubuntu3.1 amd64 [installed,local]
libsdl2-2.0-0/now 2.30.0+dfsg-1ubuntu3.1 amd64 [installed,local]
libseccomp2/now 2.5.5-1ubuntu3.1 amd64 [installed,local]
libselinux1/now 3.5-2ubuntu2.1 amd64 [installed,local]
libsemanage-common/now 3.5-1build5 all [installed,local]
libsemanage2/now 3.5-1build5 amd64 [installed,local]
libsensors-config/now 1:3.6.0-9build1 all [installed,local]
libsensors5/now 1:3.6.0-9build1 amd64 [installed,local]
libsepol2/now 3.5-2build1 amd64 [installed,local]
libserd-0-0/now 0.32.2-1 amd64 [installed,local]
libsframe1/now 2.42-4ubuntu2.5 amd64 [installed,local]
libsharpyuv0/now 1.3.2-0.4build3 amd64 [installed,local]
libshine3/now 3.1.1-2build1 amd64 [installed,local]
libslang2/now 2.3.3-3build2 amd64 [installed,local]
libsm6/now 2:1.2.3-1build3 amd64 [installed,local]
libsmartcols1/now 2.39.3-9ubuntu6.2 amd64 [installed,local]
libsnappy1v5/now 1.1.10-1build1 amd64 [installed,local]
libsndfile1/now 1.2.2-1ubuntu5.24.04.1 amd64 [installed,local]
libsndio7.0/now 1.9.0-0.3build3 amd64 [installed,local]
libsodium23/now 1.0.18-1build3 amd64 [installed,local]
libsord-0-0/now 0.16.16-2build1 amd64 [installed,local]
libsoxr0/now 0.1.3-4build3 amd64 [installed,local]
libspeex1/now 1.2.1-2ubuntu2.24.04.1 amd64 [installed,local]
libsphinxbase3t64/now 0.8+5prealpha+1-17build2 amd64 [installed,local]
libsqlite3-0/now 3.45.1-1ubuntu2.3 amd64 [installed,local]
libsratom-0-0/now 0.6.16-1build1 amd64 [installed,local]
libsrt1.5-gnutls/now 1.5.3-1build2 amd64 [installed,local]
libss2/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libssh-4/now 0.10.6-2build2 amd64 [installed,local]
libssh-gcrypt-4/now 0.10.6-2build2 amd64 [installed,local]
libssl3t64/now 3.0.13-0ubuntu3.5 amd64 [installed,local]
libstdc++-13-dev/now 13.3.0-6ubuntu2~24.04 amd64 [installed,local]
libstdc++6/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libsvtav1enc1d1/now 1.7.0+dfsg-2build1 amd64 [installed,local]
libswresample4/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libswscale7/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libsynctex2/now 2023.20230311.66589-9build3 amd64 [installed,local]
libsystemd0/now 255.4-1ubuntu8.8 amd64 [installed,local]
libtasn1-6/now 4.19.0-3ubuntu0.24.04.1 amd64 [installed,local]
libteckit0/now 2.5.12+ds1-1 amd64 [installed,local]
libtexlua53-5/now 2023.20230311.66589-9build3 amd64 [installed,local]
libthai-data/now 0.1.29-2build1 all [installed,local]
libthai0/now 0.1.29-2build1 amd64 [installed,local]
libtheora0/now 1.1.1+dfsg.1-16.1build3 amd64 [installed,local]
libtiff6/now 4.5.1+git230720-4ubuntu2.2 amd64 [installed,local]
libtinfo6/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
libtsan2/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libtwolame0/now 0.4.0-2build3 amd64 [installed,local]
libubsan1/now 14.2.0-4ubuntu2~24.04 amd64 [installed,local]
libudev1/now 255.4-1ubuntu8.8 amd64 [installed,local]
libudfread0/now 1.1.2-1build1 amd64 [installed,local]
libunibreak5/now 5.1-2build1 amd64 [installed,local]
libunistring5/now 1.1-2build1.1 amd64 [installed,local]
libusb-1.0-0/now 2:1.0.27-1 amd64 [installed,local]
libuuid1/now 2.39.3-9ubuntu6.2 amd64 [installed,local]
libva-drm2/now 2.20.0-2build1 amd64 [installed,local]
libva-x11-2/now 2.20.0-2build1 amd64 [installed,local]
libva2/now 2.20.0-2build1 amd64 [installed,local]
libvdpau1/now 1.5-2build1 amd64 [installed,local]
libvidstab1.1/now 1.1.0-2build1 amd64 [installed,local]
libvorbis0a/now 1.3.7-1build3 amd64 [installed,local]
libvorbisenc2/now 1.3.7-1build3 amd64 [installed,local]
libvorbisfile3/now 1.3.7-1build3 amd64 [installed,local]
libvpl2/now 2023.3.0-1build1 amd64 [installed,local]
libvpx9/now 1.14.0-1ubuntu2.2 amd64 [installed,local]
libvulkan1/now 1.3.275.0-1build1 amd64 [installed,local]
libwayland-client0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-cursor0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-egl1/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-server0/now 1.22.0-2.1build1 amd64 [installed,local]
libwebp7/now 1.3.2-0.4build3 amd64 [installed,local]
libwebpmux3/now 1.3.2-0.4build3 amd64 [installed,local]
libx11-6/now 2:1.8.7-1build1 amd64 [installed,local]
libx11-data/now 2:1.8.7-1build1 all [installed,local]
libx11-xcb1/now 2:1.8.7-1build1 amd64 [installed,local]
libx264-164/now 2:0.164.3108+git31e19f9-1 amd64 [installed,local]
libx265-199/now 3.5-2build1 amd64 [installed,local]
libxau6/now 1:1.0.9-1build6 amd64 [installed,local]
libxaw7/now 2:1.0.14-1build2 amd64 [installed,local]
libxcb-dri2-0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-dri3-0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-glx0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-present0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-randr0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-render0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-shape0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-shm0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-sync1/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-xfixes0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb1/now 1.15-1ubuntu2 amd64 [installed,local]
libxcursor1/now 1:1.2.1-1build1 amd64 [installed,local]
libxdmcp6/now 1:1.1.3-0ubuntu6 amd64 [installed,local]
libxext6/now 2:1.3.4-1build2 amd64 [installed,local]
libxfixes3/now 1:6.0.0-2build1 amd64 [installed,local]
libxi6/now 2:1.8.1-1build1 amd64 [installed,local]
libxkbcommon0/now 1.6.0-1build1 amd64 [installed,local]
libxml2/now 2.9.14+dfsg-1.3ubuntu3.3 amd64 [installed,local]
libxmu6/now 2:1.1.3-3build2 amd64 [installed,local]
libxpm4/now 1:3.5.17-1build2 amd64 [installed,local]
libxrandr2/now 2:1.5.2-2build1 amd64 [installed,local]
libxrender1/now 1:0.9.10-1.1build1 amd64 [installed,local]
libxshmfence1/now 1.3-1build5 amd64 [installed,local]
libxss1/now 1:1.2.3-1build3 amd64 [installed,local]
libxt6t64/now 1:1.2.1-1.2build1 amd64 [installed,local]
libxv1/now 2:1.0.11-1.1build1 amd64 [installed,local]
libxvidcore4/now 2:1.3.7-1build1 amd64 [installed,local]
libxxf86vm1/now 1:1.1.4-1build4 amd64 [installed,local]
libxxhash0/now 0.8.2-2build1 amd64 [installed,local]
libyaml-0-2/now 0.2.5-1build1 amd64 [installed,local]
libzimg2/now 3.0.5+ds1-1build1 amd64 [installed,local]
libzix-0-0/now 0.4.2-2build1 amd64 [installed,local]
libzmq5/now 4.3.5-1build2 amd64 [installed,local]
libzstd1/now 1.5.5+dfsg2-2build1.1 amd64 [installed,local]
libzvbi-common/now 0.2.42-2 all [installed,local]
libzvbi0t64/now 0.2.42-2 amd64 [installed,local]
libzzip-0-13t64/now 0.13.72+dfsg.1-1.2build1 amd64 [installed,local]
linux-libc-dev/now 6.8.0-62.65 amd64 [installed,local]
locales/now 2.39-0ubuntu8.4 all [installed,local]
login/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
logsave/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
lto-disabled-list/now 47 all [installed,local]
make/now 4.3-4.1build2 amd64 [installed,local]
mawk/now 1.3.4.20240123-1build1 amd64 [installed,local]
media-types/now 10.1.0 all [installed,local]
mesa-libgallium/now 24.2.8-1ubuntu1~24.04.1 amd64 [installed,local]
mount/now 2.39.3-9ubuntu6.2 amd64 [installed,local]
nano-tiny/now 7.2-2ubuntu0.1 amd64 [installed,local]
ncurses-base/now 6.4+20240113-1ubuntu2 all [installed,local]
ncurses-bin/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
netbase/now 6.4 all [installed,local]
ocl-icd-libopencl1/now 2.3.2-1build1 amd64 [installed,local]
openjdk-17-jre-headless/now 17.0.15+6~us1-0ubuntu1~24.04 amd64 [installed,local]
openssh-client/now 1:9.6p1-3ubuntu13.12 amd64 [installed,local]
openssl/now 3.0.13-0ubuntu3.5 amd64 [installed,local]
pandoc-data/now 3.1.3-1 all [installed,local]
pandoc/now 3.1.3+ds-2 amd64 [installed,local]
passwd/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
patch/now 2.7.6-7build3 amd64 [installed,local]
perl-base/now 5.38.2-3.2ubuntu0.1 amd64 [installed,local]
perl-modules-5.38/now 5.38.2-3.2ubuntu0.1 all [installed,local]
perl/now 5.38.2-3.2ubuntu0.1 amd64 [installed,local]
pfb2t1c2pfb/now 0.3-11build1 amd64 [installed,local]
poppler-data/now 0.4.12-1 all [installed,local]
preview-latex-style/now 13.2-1 all [installed,local]
procps/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
python3-minimal/now 3.12.3-0ubuntu2 amd64 [installed,local]
python3.12-minimal/now 3.12.3-1ubuntu0.7 amd64 [installed,local]
python3.12/now 3.12.3-1ubuntu0.7 amd64 [installed,local]
python3/now 3.12.3-0ubuntu2 amd64 [installed,local]
readline-common/now 8.2-4build1 all [installed,local]
rpcsvc-proto/now 1.4.2-0ubuntu7 amd64 [installed,local]
run-one/now 1.17-0ubuntu2 all [installed,local]
sed/now 4.9-2build1 amd64 [installed,local]
sensible-utils/now 0.0.22 all [installed,local]
shared-mime-info/now 2.4-4 amd64 [installed,local]
sudo/now 1.9.15p5-3ubuntu5 amd64 [installed,local]
sysvinit-utils/now 3.08-6ubuntu3 amd64 [installed,local]
t1utils/now 1.41-4build3 amd64 [installed,local]
tar/now 1.35+dfsg-3build1 amd64 [installed,local]
teckit/now 2.5.12+ds1-1 amd64 [installed,local]
tex-common/now 6.18 all [installed,local]
texlive-base/now 2023.20240207-1 all [installed,local]
texlive-binaries/now 2023.20230311.66589-9build3 amd64 [installed,local]
texlive-fonts-recommended/now 2023.20240207-1 all [installed,local]
texlive-latex-base/now 2023.20240207-1 all [installed,local]
texlive-latex-extra/now 2023.20240207-1 all [installed,local]
texlive-latex-recommended/now 2023.20240207-1 all [installed,local]
texlive-pictures/now 2023.20240207-1 all [installed,local]
texlive-plain-generic/now 2023.20240207-1 all [installed,local]
texlive-xetex/now 2023.20240207-1 all [installed,local]
tini/now 0.19.0-1 amd64 [installed,local]
tipa/now 2:1.3-21 all [installed,local]
tzdata/now 2025b-0ubuntu0.24.04.1 all [installed,local]
ubuntu-keyring/now 2023.11.28.1 all [installed,local]
ucf/now 3.0043+nmu1 all [installed,local]
unminimize/now 0.2.1 amd64 [installed,local]
unzip/now 6.0-28ubuntu4.1 amd64 [installed,local]
util-linux/now 2.39.3-9ubuntu6.2 amd64 [installed,local]
vim-common/now 2:9.1.0016-1ubuntu7.8 all [installed,local]
vim-tiny/now 2:9.1.0016-1ubuntu7.8 amd64 [installed,local]
wget/now 1.21.4-1ubuntu4.1 amd64 [installed,local]
x11-common/now 1:7.7+23ubuntu3 all [installed,local]
xclip/now 0.13-3 amd64 [installed,local]
xdg-utils/now 1.1.3-4.1ubuntu3 all [installed,local]
xfonts-encodings/now 1:1.0.5-0ubuntu2 all [installed,local]
xfonts-utils/now 1:7.7+6build3 amd64 [installed,local]
xkb-data/now 2.41-2ubuntu1.1 all [installed,local]
xz-utils/now 5.6.1+really5.4.5-1ubuntu0.2 amd64 [installed,local]
zlib1g/now 1:1.3.dfsg-3.1ubuntu2.1 amd64 [installed,local]
```

## Apache Spark

`/usr/local/spark/bin/spark-submit --version`:

```text
WARNING: Using incubator modules: jdk.incubator.vector
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 4.0.0
      /_/

Using Scala version 2.13.16, OpenJDK 64-Bit Server VM, 17.0.15
Branch HEAD
Compiled by user wenchen on 2025-05-19T07:58:03Z
Revision fa33ea000a0bda9e5a3fa1af98e8e85b8cc5e4d4
Url https://github.com/apache/spark
Type --help for more information.
```

## R Packages

`R --version`:

```text
R version 4.4.3 (2025-02-28) -- "Trophy Case"
Copyright (C) 2025 The R Foundation for Statistical Computing
Platform: x86_64-conda-linux-gnu

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under the terms of the
GNU General Public License versions 2 or 3.
For more information about these matters see
https://www.gnu.org/licenses/.
```

`R --silent -e 'installed.packages(.Library)[, c(1,3)]'`:

```text
> installed.packages(.Library)[, c(1,3)]
             Package        Version
askpass      "askpass"      "1.2.1"
base         "base"         "4.4.3"
base64enc    "base64enc"    "0.1-3"
bitops       "bitops"       "1.0-9"
blob         "blob"         "1.2.4"
cli          "cli"          "3.6.5"
codetools    "codetools"    "0.2-20"
colorspace   "colorspace"   "2.1-1"
compiler     "compiler"     "4.4.3"
config       "config"       "0.3.2"
crayon       "crayon"       "1.5.3"
curl         "curl"         "6.2.2"
datasets     "datasets"     "4.4.3"
DBI          "DBI"          "1.2.3"
dbplyr       "dbplyr"       "2.5.0"
digest       "digest"       "0.6.37"
dplyr        "dplyr"        "1.1.4"
ellipsis     "ellipsis"     "0.3.2"
evaluate     "evaluate"     "1.0.4"
fansi        "fansi"        "1.0.6"
farver       "farver"       "2.1.2"
fastmap      "fastmap"      "1.2.0"
generics     "generics"     "0.1.4"
ggplot2      "ggplot2"      "3.5.2"
globals      "globals"      "0.18.0"
glue         "glue"         "1.8.0"
graphics     "graphics"     "4.4.3"
grDevices    "grDevices"    "4.4.3"
grid         "grid"         "4.4.3"
gtable       "gtable"       "0.3.6"
htmltools    "htmltools"    "0.5.8.1"
httr         "httr"         "1.4.7"
IRdisplay    "IRdisplay"    "1.1"
IRkernel     "IRkernel"     "1.3.2"
isoband      "isoband"      "0.2.7"
jsonlite     "jsonlite"     "2.0.0"
labeling     "labeling"     "0.4.3"
lattice      "lattice"      "0.22-7"
lifecycle    "lifecycle"    "1.0.4"
magrittr     "magrittr"     "2.0.3"
MASS         "MASS"         "7.3-64"
Matrix       "Matrix"       "1.7-3"
methods      "methods"      "4.4.3"
mgcv         "mgcv"         "1.9-3"
mime         "mime"         "0.13"
munsell      "munsell"      "0.5.1"
nlme         "nlme"         "3.1-168"
openssl      "openssl"      "2.3.3"
parallel     "parallel"     "4.4.3"
pbdZMQ       "pbdZMQ"       "0.3-14"
pillar       "pillar"       "1.10.2"
pkgconfig    "pkgconfig"    "2.0.3"
purrr        "purrr"        "1.0.4"
R6           "R6"           "2.6.1"
RColorBrewer "RColorBrewer" "1.1-3"
RCurl        "RCurl"        "1.98-1.16"
repr         "repr"         "1.1.7"
rlang        "rlang"        "1.1.6"
rstudioapi   "rstudioapi"   "0.17.1"
scales       "scales"       "1.4.0"
sparklyr     "sparklyr"     "1.9.0"
splines      "splines"      "4.4.3"
stats        "stats"        "4.4.3"
stats4       "stats4"       "4.4.3"
stringi      "stringi"      "1.8.7"
stringr      "stringr"      "1.5.1"
sys          "sys"          "3.4.3"
tcltk        "tcltk"        "4.4.3"
tibble       "tibble"       "3.3.0"
tidyr        "tidyr"        "1.3.1"
tidyselect   "tidyselect"   "1.2.1"
tools        "tools"        "4.4.3"
utf8         "utf8"         "1.2.6"
utils        "utils"        "4.4.3"
uuid         "uuid"         "1.2-1"
vctrs        "vctrs"        "0.6.5"
viridisLite  "viridisLite"  "0.4.2"
withr        "withr"        "3.0.2"
xml2         "xml2"         "1.3.8"
yaml         "yaml"         "2.3.10"
>
>
```
