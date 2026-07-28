# Build manifest for image: datascience-notebook:c49624e35d4f

## Build Info

- Build timestamp: 2026-07-28T21:08:26Z
- Docker image: `quay.io/mathbunnyru/datascience-notebook:c49624e35d4f`
- Docker image size: 9.81GB
- Git commit SHA: [c49624e35d4ffa670e5650f623880d1e210d980e](https://github.com/mathbunnyru/docker-stacks/commit/c49624e35d4ffa670e5650f623880d1e210d980e)
- Git commit message:

```text
Rework Rosetta junk cleanup in all images

The cleanup in scipy-notebook was placed after the font cache priming,
so the cache was deleted from the image
and had to be rebuilt in every container on first matplotlib import.
Other images baked an empty ~/.cache/rosetta directory into locally built images,
because their last RUN executes commands after the cleanup,
and pytorch/tensorflow images had no cleanup at all.

docker-stacks-foundation now pre-creates ~/.cache owned by the user,
so Rosetta junk can only appear inside it
and it is enough to remove only the junk directory everywhere.
Every image removes the junk in a dedicated RUN statement in the end,
the removal doesn't re-create the junk,
because it only appears when a new process starts.
Also drop the heavily duplicated explanation comments
and add tests checking that the font cache is populated
and that no Rosetta junk is baked into the images.
The junk test inspects the image without running it,
since the junk directory is created at runtime under Rosetta on macOS.
```

## Python Packages

Python 3.13.14

`conda info`:

```text
     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 26.5.3
    conda-build version : not installed
         python version : 3.13.14.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=zen2
                          __conda=26.5.3=0
                          __glibc=2.39=0
                          __linux=6.17.0=0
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
    temporary directory : /tmp
               platform : linux-64
             user-agent : conda/26.5.3 requests/2.34.2 CPython/3.13.14 Linux/6.17.0-1020-azure ubuntu/24.04.4 glibc/2.39 solver/libmamba conda-libmamba-solver/26.7.0 libmambapy/2.8.1
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

`mamba info`:

```text
       libmamba version : 2.8.1
          mamba version : 2.8.1
           curl version : libcurl/8.21.0 OpenSSL/3.6.3 zlib/1.3.2 zstd/1.5.7 libpsl/0.22.0 libssh2/1.11.1 nghttp2/1.68.1 mit-krb5/1.22.2
     libarchive version : libarchive 3.8.9 zlib/1.3.2 liblzma/5.8.3 bz2lib/1.0.8 liblz4/1.10.0 libzstd/1.5.7 liblzo2/2.10 openssl/3.5.7 libb2/bundled
       envs directories : /opt/conda/envs
          package cache : /opt/conda/pkgs
                          /home/jovyan/.mamba/pkgs
            environment : base
           env location : /opt/conda
      user config files : /home/jovyan/.mambarc
 populated config files : /opt/conda/.condarc
       virtual packages : __unix=0=0
                          __linux=6.17.0=0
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

  Name                              Version       Build                    Channel
────────────────────────────────────────────────────────────────────────────────────────
  _openmp_mutex                     4.5           20_gnu                   conda-forge
  _python_abi3_support              1.0           hd8ed1ab_3               conda-forge
  _r-mutex                          1.0.1         anacondar_1              conda-forge
  aiohappyeyeballs                  2.7.1         pyhd8ed1ab_0             conda-forge
  aiohttp                           3.14.3        py313hd6074c6_0          conda-forge
  aiosignal                         1.4.0         pyhd8ed1ab_0             conda-forge
  alembic                           1.18.5        pyhcf101f3_0             conda-forge
  altair                            6.2.2         pyhd8ed1ab_0             conda-forge
  annotated-types                   0.8.0         pyhd8ed1ab_0             conda-forge
  anyio                             4.14.2        pyhcf101f3_0             conda-forge
  aom                               3.14.1        pl5321h039972f_1         conda-forge
  archspec                          0.2.5         pyhd8ed1ab_0             conda-forge
  argon2-cffi                       25.1.0        pyhd8ed1ab_0             conda-forge
  argon2-cffi-bindings              25.1.0        py313h07c4f96_2          conda-forge
  arrow                             1.4.0         pyhcf101f3_0             conda-forge
  asttokens                         3.0.2         pyhd8ed1ab_0             conda-forge
  async-lru                         2.3.0         pyhcf101f3_0             conda-forge
  attrs                             26.1.0        pyhcf101f3_0             conda-forge
  aws-c-auth                        0.10.4        hb7a77c6_1               conda-forge
  aws-c-cal                         0.9.14        h2aa3ae6_4               conda-forge
  aws-c-common                      0.14.2        hb03c661_0               conda-forge
  aws-c-compression                 0.3.2         h720e601_4               conda-forge
  aws-c-event-stream                0.7.1         h6ffeea8_4               conda-forge
  aws-c-http                        0.11.0        h38ae05a_4               conda-forge
  aws-c-io                          0.27.3        h6f4d18d_1               conda-forge
  aws-c-mqtt                        0.16.0        h21f4ec5_2               conda-forge
  aws-c-s3                          0.12.8        h46fcd08_1               conda-forge
  aws-c-sdkutils                    0.2.7         h720e601_2               conda-forge
  aws-checksums                     0.2.10        h720e601_4               conda-forge
  aws-crt-cpp                       0.40.1        h102d43b_3               conda-forge
  aws-sdk-cpp                       1.11.833      hc7390e0_9               conda-forge
  azure-core-cpp                    1.16.3        h206d751_0               conda-forge
  azure-identity-cpp                1.13.3        h71f81a8_2               conda-forge
  azure-storage-blobs-cpp           12.18.0       h74b55db_1               conda-forge
  azure-storage-common-cpp          12.14.0       hf596fc9_1               conda-forge
  azure-storage-files-datalake-cpp  12.16.0       h1f05bef_1               conda-forge
  babel                             2.18.0        pyhcf101f3_1             conda-forge
  backports.zstd                    1.6.0         py313h18e8e13_0          conda-forge
  beautifulsoup4                    4.15.0        pyha770c72_0             conda-forge
  binutils_impl_linux-64            2.46.1        default_hfdba357_102     conda-forge
  binutils_linux-64                 2.46.1        default_h4852527_102     conda-forge
  blas                              2.308         openblas                 conda-forge
  blas-devel                        3.11.0        8_h1ea3ea9_openblas      conda-forge
  bleach                            6.4.0         pyhcf101f3_0             conda-forge
  bleach-with-css                   6.4.0         hac0b51c_0               conda-forge
  blinker                           1.9.0         pyhff2d567_0             conda-forge
  blosc                             1.21.6        he440d0b_1               conda-forge
  bokeh                             3.9.2         pyhd8ed1ab_0             conda-forge
  boltons                           26.1.0        pyhd8ed1ab_0             conda-forge
  bottleneck                        1.6.0         np2py313hc18bace_3       conda-forge
  brotli                            1.2.0         hed03a55_1               conda-forge
  brotli-bin                        1.2.0         hb03c661_1               conda-forge
  brotli-python                     1.2.0         py313hf159716_1          conda-forge
  brunsli                           0.1           hd1e3526_2               conda-forge
  bwidget                           1.10.1        ha770c72_1               conda-forge
  bzip2                             1.0.8         hda65f42_9               conda-forge
  c-ares                            1.34.8        hb03c661_0               conda-forge
  c-blosc2                          3.2.3         hc31b594_0               conda-forge
  ca-certificates                   2026.7.22     hbd8a1cb_0               conda-forge
  cached-property                   1.5.2         hd8ed1ab_2               conda-forge
  cached_property                   1.5.2         pyha770c72_2             conda-forge
  cairo                             1.18.4        he90730b_1               conda-forge
  certifi                           2026.7.22     pyhd8ed1ab_0             conda-forge
  certipy                           0.2.3         pyhcf101f3_0             conda-forge
  cffi                              2.1.0         py313hf46b229_0          conda-forge
  charls                            2.4.4         hecca717_0               conda-forge
  charset-normalizer                3.4.9         pyhd8ed1ab_0             conda-forge
  click                             8.4.2         pyhc90fa1f_0             conda-forge
  cloudpickle                       3.1.2         pyhcf101f3_1             conda-forge
  colorama                          0.4.6         pyhd8ed1ab_1             conda-forge
  comm                              0.2.3         pyhe01879c_0             conda-forge
  conda                             26.5.3        py313hd5f5364_2          conda-forge
  conda-index                       0.12.1        pyhd8ed1ab_0             conda-forge
  conda-libmamba-solver             26.7.0        pyhcf101f3_0             conda-forge
  conda-lockfiles                   0.2.1         pyhd8ed1ab_0             conda-forge
  conda-package-handling            2.5.0         pyhcf101f3_0             conda-forge
  conda-package-streaming           0.13.0        pyhd8ed1ab_0             conda-forge
  conda-pypi                        0.11.0        py313hd5f5364_1          conda-forge
  conda-rattler-solver              0.1.1         pyhcf101f3_0             conda-forge
  conda-self                        0.2.1         pyhd8ed1ab_0             conda-forge
  contourpy                         1.3.3         py313hc8edb43_4          conda-forge
  cpp-expected                      1.3.1         h171cf75_0               conda-forge
  cpython                           3.13.14       py313hd8ed1ab_100        conda-forge
  cryptography                      49.0.0        py313heb322e3_0          conda-forge
  curl                              8.21.0        hae6b9f4_2               conda-forge
  cycler                            0.12.1        pyhcf101f3_2             conda-forge
  cython                            3.2.9         py313hc80a56d_0          conda-forge
  cytoolz                           1.1.0         py313h07c4f96_2          conda-forge
  dask                              2026.7.1      pyhc364b38_0             conda-forge
  dask-core                         2026.7.1      pyhc364b38_0             conda-forge
  dav1d                             1.2.1         hd590300_0               conda-forge
  debugpy                           1.8.21        py313h5d5ffb9_0          conda-forge
  decorator                         5.3.1         pyhd8ed1ab_0             conda-forge
  defusedxml                        0.7.1         pyhd8ed1ab_0             conda-forge
  dill                              0.4.1         pyhcf101f3_0             conda-forge
  distributed                       2026.7.1      pyhc364b38_0             conda-forge
  distro                            1.9.0         pyhd8ed1ab_1             conda-forge
  et_xmlfile                        2.0.0         pyhd8ed1ab_1             conda-forge
  exceptiongroup                    1.3.1         pyhd8ed1ab_0             conda-forge
  executing                         2.2.1         pyhd8ed1ab_0             conda-forge
  filelock                          3.32.0        pyhd8ed1ab_0             conda-forge
  fmt                               12.1.0        hff5e90c_0               conda-forge
  font-ttf-dejavu-sans-mono         2.37          hab24e00_0               conda-forge
  font-ttf-inconsolata              3.000         h77eed37_0               conda-forge
  font-ttf-source-code-pro          2.038         h77eed37_0               conda-forge
  font-ttf-ubuntu                   0.83          h77eed37_3               conda-forge
  fontconfig                        2.18.2        h27c8c51_0               conda-forge
  fonts-conda-ecosystem             1             0                        conda-forge
  fonts-conda-forge                 1             hc364b38_1               conda-forge
  fonttools                         4.63.0        py313h3dea7bd_0          conda-forge
  fqdn                              1.5.1         pyhd8ed1ab_1             conda-forge
  freetype                          2.14.3        ha770c72_0               conda-forge
  fribidi                           1.0.16        hb03c661_0               conda-forge
  frozendict                        2.4.7         pyh851646a_2             conda-forge
  frozenlist                        1.8.0         py313h6b9daa2_0          conda-forge
  fsspec                            2026.6.0      pyhd8ed1ab_0             conda-forge
  gcc_impl_linux-64                 15.2.0        h8ddf172_20              conda-forge
  gcc_linux-64                      15.2.0        h7be306e_28              conda-forge
  gflags                            2.3.1         h54a6638_0               conda-forge
  gfortran_impl_linux-64            15.2.0        hb7147c0_20              conda-forge
  giflib                            5.2.2         ha257d8a_1               conda-forge
  gitdb                             4.0.12        pyhd8ed1ab_0             conda-forge
  gitpython                         3.1.57        pyhd8ed1ab_0             conda-forge
  glog                              0.7.1         hb7133d2_1               conda-forge
  gmp                               6.3.0         hac33072_2               conda-forge
  gmpy2                             2.3.0         py313h86d8783_1          conda-forge
  graphite2                         1.3.15        hecca717_0               conda-forge
  greenlet                          3.5.4         py313h5d5ffb9_0          conda-forge
  gsl                               2.7           he838d99_0               conda-forge
  gxx_impl_linux-64                 15.2.0        he8f701c_20              conda-forge
  gxx_linux-64                      15.2.0        h71fc77c_28              conda-forge
  h11                               0.16.0        pyhcf101f3_1             conda-forge
  h2                                4.4.0         pyhcf101f3_0             conda-forge
  h5py                              3.16.0        nompi_py313h22c32d4_102  conda-forge
  harfbuzz                          14.2.1        ha770c72_1               conda-forge
  hdf5                              2.1.0         nompi_h654f344_110       conda-forge
  hpack                             4.2.0         pyhd8ed1ab_0             conda-forge
  httpcore                          1.0.9         pyh29332c3_0             conda-forge
  httpx                             0.28.1        pyhd8ed1ab_0             conda-forge
  hyperframe                        6.1.0         pyhd8ed1ab_0             conda-forge
  icu                               78.3          h54a6638_2               conda-forge
  idna                              3.18          pyhcf101f3_0             conda-forge
  imagecodecs                       2026.6.26     py313h0a75093_3          conda-forge
  imageio                           2.37.0        pyhfb79c49_0             conda-forge
  importlib-metadata                9.0.0         pyhcf101f3_0             conda-forge
  ipykernel                         7.3.0         pyha191276_0             conda-forge
  ipympl                            0.10.0        pyhcf101f3_0             conda-forge
  ipython                           9.15.0        pyh53cf698_0             conda-forge
  ipython_genutils                  0.2.0         pyhd8ed1ab_2             conda-forge
  ipython_pygments_lexers           1.1.1         pyhd8ed1ab_0             conda-forge
  ipywidgets                        8.1.8         pyhd8ed1ab_0             conda-forge
  isoduration                       20.11.0       pyhd8ed1ab_1             conda-forge
  jedi                              0.20.0        pyhcf101f3_0             conda-forge
  jinja2                            3.1.6         pyhcf101f3_1             conda-forge
  joblib                            1.5.3         pyhd8ed1ab_0             conda-forge
  json5                             0.15.0        pyhd8ed1ab_0             conda-forge
  jsonpatch                         1.33          pyhd8ed1ab_1             conda-forge
  jsonpointer                       3.1.1         pyhcf101f3_0             conda-forge
  jsonschema                        4.26.0        pyhcf101f3_0             conda-forge
  jsonschema-specifications         2025.9.1      pyhcf101f3_0             conda-forge
  jsonschema-with-format-nongpl     4.26.0        hcf101f3_0               conda-forge
  jupyter-builder                   1.1.1         pyhcf101f3_0             conda-forge
  jupyter-lsp                       2.3.1         pyhcf101f3_0             conda-forge
  jupyter-pluto-proxy               0.1.2         pyhd8ed1ab_0             conda-forge
  jupyter-server-proxy              4.5.0         pyhcf101f3_1             conda-forge
  jupyter_client                    8.9.1         pyhcf101f3_0             conda-forge
  jupyter_core                      5.9.1         pyhc90fa1f_0             conda-forge
  jupyter_events                    0.12.1        pyhcf101f3_0             conda-forge
  jupyter_server                    2.20.0        pyhcf101f3_0             conda-forge
  jupyter_server_terminals          0.5.4         pyhcf101f3_0             conda-forge
  jupyterhub-base                   5.5.0         pyhc90fa1f_0             conda-forge
  jupyterhub-singleuser             5.5.0         hb42b831_0               conda-forge
  jupyterlab                        4.6.2         pyhd8ed1ab_0             conda-forge
  jupyterlab-git                    0.54.0        pyh6e2b5a4_0             conda-forge
  jupyterlab-git-core               0.54.0        pyhcf101f3_0             conda-forge
  jupyterlab_pygments               0.3.0         pyhd8ed1ab_2             conda-forge
  jupyterlab_server                 2.28.0        pyhcf101f3_0             conda-forge
  jupyterlab_widgets                3.0.16        pyhcf101f3_1             conda-forge
  jxrlib                            1.1           hd590300_3               conda-forge
  kernel-headers_linux-64           6.12.0        he073ed8_6               conda-forge
  keyutils                          1.6.3         hb9d3cd8_0               conda-forge
  kiwisolver                        1.5.0         py313hc8edb43_0          conda-forge
  krb5                              1.22.2        hbde042b_1               conda-forge
  lark                              1.3.1         pyhd8ed1ab_0             conda-forge
  lazy-loader                       0.5           pyhd8ed1ab_0             conda-forge
  lcms2                             2.19.1        h0c24ade_1               conda-forge
  ld_impl_linux-64                  2.46.1        default_hbd61a6d_102     conda-forge
  lerc                              4.2.0         hdb68285_0               conda-forge
  libabseil                         20260526.0    cxx17_h7b12aa8_1         conda-forge
  libaec                            1.1.5         h088129d_0               conda-forge
  libarchive                        3.8.9         gpl_hc2c16d8_100         conda-forge
  libarrow                          25.0.0        h32b7842_3_cpu           conda-forge
  libarrow-acero                    25.0.0        h635bf11_3_cpu           conda-forge
  libarrow-compute                  25.0.0        h53684a4_3_cpu           conda-forge
  libarrow-dataset                  25.0.0        h635bf11_3_cpu           conda-forge
  libarrow-substrait                25.0.0        h66fbfdd_3_cpu           conda-forge
  libavif16                         1.4.2         h0ed3d04_3               conda-forge
  libblas                           3.11.0        8_h4a7cf45_openblas      conda-forge
  libbrotlicommon                   1.2.0         hb03c661_1               conda-forge
  libbrotlidec                      1.2.0         hb03c661_1               conda-forge
  libbrotlienc                      1.2.0         hb03c661_1               conda-forge
  libcblas                          3.11.0        8_h0358290_openblas      conda-forge
  libcrc32c                         1.1.2         h9c3ff4c_0               conda-forge
  libcurl                           8.21.0        hae6b9f4_2               conda-forge
  libdeflate                        1.25          h17f619e_0               conda-forge
  libedit                           3.1.20250104  pl5321h7949ede_0         conda-forge
  libev                             4.33          hd590300_2               conda-forge
  libevent                          2.1.12        hf998b51_1               conda-forge
  libexpat                          2.8.1         hecca717_1               conda-forge
  libffi                            3.5.2         h3435931_0               conda-forge
  libfreetype                       2.14.3        ha770c72_0               conda-forge
  libfreetype6                      2.14.3        h73754d4_0               conda-forge
  libgcc                            15.2.0        he0feb66_20              conda-forge
  libgcc-devel_linux-64             15.2.0        hcc6f6b0_120             conda-forge
  libgcc-ng                         15.2.0        h69a702a_20              conda-forge
  libgfortran                       15.2.0        h69a702a_20              conda-forge
  libgfortran5                      15.2.0        h68bc16d_20              conda-forge
  libgit2                           1.9.6         hc20babb_0               conda-forge
  libglib                           2.88.2        h0d30a3d_0               conda-forge
  libgomp                           15.2.0        he0feb66_20              conda-forge
  libgoogle-cloud                   3.7.0         hbc29df5_0               conda-forge
  libgoogle-cloud-storage           3.7.0         hdbdcf42_0               conda-forge
  libgrpc                           1.82.1        h792040b_0               conda-forge
  libharfbuzz                       14.2.1        h17a8019_1               conda-forge
  libharfbuzz-devel                 14.2.1        h17a8019_1               conda-forge
  libhwy                            1.4.0         h3a9caae_0               conda-forge
  libiconv                          1.18          h3b78370_2               conda-forge
  libjpeg-turbo                     3.2.0         hb03c661_0               conda-forge
  libjxl                            0.12.0        h174a0a3_1               conda-forge
  liblapack                         3.11.0        8_h47877c9_openblas      conda-forge
  liblapacke                        3.11.0        8_h6ae95b6_openblas      conda-forge
  liblzma                           5.8.3         hb03c661_0               conda-forge
  libmamba                          2.8.1         hd28c85e_0               conda-forge
  libmamba-spdlog                   2.8.1         h9b73f26_0               conda-forge
  libmambapy                        2.8.1         py313h98ba461_0          conda-forge
  libmpdec                          4.0.0         hb03c661_1               conda-forge
  libmsgpack-c                      6.1.0         h54a6638_6               conda-forge
  libnghttp2                        1.68.1        h877daf1_0               conda-forge
  libopenblas                       0.3.33        pthreads_h94d23a6_0      conda-forge
  libopentelemetry-cpp              1.27.0        h3133023_1               conda-forge
  libopentelemetry-cpp-headers      1.27.0        ha770c72_1               conda-forge
  libparquet                        25.0.0        h7376487_3_cpu           conda-forge
  libpng                            1.6.58        h421ea60_0               conda-forge
  libprotobuf                       7.35.1        h2840a7c_2               conda-forge
  libpsl                            0.22.0        h49b2146_1               conda-forge
  libraqm                           0.11.0        h6406941_0               conda-forge
  libre2-11                         2025.11.05    h60473fc_2               conda-forge
  libsanitizer                      15.2.0        h984fb3e_20              conda-forge
  libsodium                         1.0.22        h280c20c_1               conda-forge
  libsolv                           0.7.39        h9463b59_0               conda-forge
  libsqlite                         3.53.4        hf4e2dac_0               conda-forge
  libssh2                           1.11.1        hcf80075_0               conda-forge
  libstdcxx                         15.2.0        h934c35e_20              conda-forge
  libstdcxx-devel_linux-64          15.2.0        hd446a21_120             conda-forge
  libstdcxx-ng                      15.2.0        hdf11a46_20              conda-forge
  libthrift                         0.22.0        h7d032f7_2               conda-forge
  libtiff                           4.7.2         h9d88235_0               conda-forge
  libutf8proc                       2.11.3        hfe17d71_0               conda-forge
  libuuid                           2.42.2        h5347b49_0               conda-forge
  libuv                             1.52.1        h280c20c_0               conda-forge
  libwebp-base                      1.6.0         hd42ef1d_0               conda-forge
  libxcb                            1.17.0        h8a09558_0               conda-forge
  libxml2                           2.15.3        h49c6c72_0               conda-forge
  libxml2-16                        2.15.3        hca6bf5a_0               conda-forge
  libzlib                           1.3.2         h25fd6f3_2               conda-forge
  libzopfli                         1.0.3         h9c3ff4c_0               conda-forge
  llvmlite                          0.48.0        py313h6b4ec16_1          conda-forge
  locket                            1.0.0         pyhd8ed1ab_0             conda-forge
  lz4                               4.4.5         py313h28739b2_1          conda-forge
  lz4-c                             1.10.0        h5888daf_1               conda-forge
  lzo                               2.10          h280c20c_1002            conda-forge
  make                              4.4.1         hb9d3cd8_2               conda-forge
  mako                              1.3.12        pyhcf101f3_0             conda-forge
  mamba                             2.8.1         h73a5c8a_0               conda-forge
  markupsafe                        3.0.3         py313h3dea7bd_1          conda-forge
  matplotlib-base                   3.11.1        py313h134213a_2          conda-forge
  matplotlib-inline                 0.2.2         pyhd8ed1ab_0             conda-forge
  menuinst                          2.5.2         py313hd5f5364_0          conda-forge
  mistune                           3.3.4         pyhcf101f3_0             conda-forge
  mpc                               1.4.0         he0a73b1_0               conda-forge
  mpfr                              4.2.2         he0a73b1_0               conda-forge
  mpmath                            1.4.1         pyhd8ed1ab_0             conda-forge
  msgpack-python                    1.2.1         py313hc8edb43_1          conda-forge
  multidict                         6.7.1         py313h3dea7bd_0          conda-forge
  munkres                           1.1.4         pyhd8ed1ab_1             conda-forge
  narwhals                          2.24.0        pyhcf101f3_0             conda-forge
  nbclassic                         1.3.3         pyhcf101f3_0             conda-forge
  nbclient                          0.11.0        pyhd8ed1ab_0             conda-forge
  nbconvert-core                    7.17.1        pyhcf101f3_0             conda-forge
  nbdime                            4.0.4         pyhcf101f3_0             conda-forge
  nbformat                          5.10.4        pyhd8ed1ab_1             conda-forge
  ncurses                           6.6           hdb14827_0               conda-forge
  nest-asyncio                      1.6.0         pyhd8ed1ab_1             conda-forge
  nest-asyncio2                     1.7.2         pyhcf101f3_0             conda-forge
  networkx                          3.6.1         pyhcf101f3_0             conda-forge
  nlohmann_json                     3.12.0        h54a6638_1               conda-forge
  nlohmann_json-abi                 3.12.0        h0f90c79_1               conda-forge
  nomkl                             1.0           h5ca1d4c_0               conda-forge
  notebook                          7.6.1         pyhcf101f3_0             conda-forge
  notebook-shim                     0.2.4         pyhd8ed1ab_1             conda-forge
  numba                             0.66.0        py313h7afe1cf_0          conda-forge
  numexpr                           2.14.2        py313h24ae7f9_100        conda-forge
  numpy                             2.4.6         py313hf6604e3_0          conda-forge
  oauthlib                          3.3.1         pyhd8ed1ab_0             conda-forge
  openblas                          0.3.33        pthreads_h6ec200e_0      conda-forge
  openjpeg                          2.5.4         h55fea9a_0               conda-forge
  openjph                           0.31.0        h8d634f6_0               conda-forge
  openpyxl                          3.1.5         py313ha4be090_3          conda-forge
  openssl                           3.6.3         h35e630c_0               conda-forge
  orc                               2.3.1         h443056b_0               conda-forge
  overrides                         7.7.0         pyhd8ed1ab_1             conda-forge
  packaging                         26.2          pyhc364b38_0             conda-forge
  pamela                            1.2.0         pyhd8ed1ab_1             conda-forge
  pandas                            3.0.3         py313hbfd7664_0          conda-forge
  pandoc                            3.10.1        ha770c72_0               conda-forge
  pandocfilters                     1.5.0         pyhd8ed1ab_0             conda-forge
  pango                             1.58.0        hda50119_0               conda-forge
  parso                             0.8.7         pyhcf101f3_0             conda-forge
  partd                             1.4.2         pyhd8ed1ab_0             conda-forge
  patsy                             1.0.2         pyhcf101f3_0             conda-forge
  pcre2                             10.47         haa7fec5_0               conda-forge
  pexpect                           4.9.0         pyhd8ed1ab_1             conda-forge
  pillow                            12.3.0        py313h80991f8_0          conda-forge
  pip                               26.1.2        pyh145f28c_0             conda-forge
  pixman                            0.46.4        h54a6638_2               conda-forge
  platformdirs                      4.11.0        pyhcf101f3_0             conda-forge
  pluggy                            1.6.0         pyhf9edf01_1             conda-forge
  prometheus-cpp                    1.3.0         ha5d0236_0               conda-forge
  prometheus_client                 0.26.0        pyhd8ed1ab_0             conda-forge
  prompt-toolkit                    3.0.53        pyha770c72_0             conda-forge
  propcache                         0.5.2         py313h3dea7bd_0          conda-forge
  protobuf                          7.35.1        py313h098d647_1          conda-forge
  psutil                            7.2.2         py313h54dd161_0          conda-forge
  pthread-stubs                     0.4           hb9d3cd8_1002            conda-forge
  ptyprocess                        0.7.0         pyhd8ed1ab_1             conda-forge
  pure_eval                         0.2.3         pyhd8ed1ab_1             conda-forge
  py-cpuinfo                        9.0.0         pyhd8ed1ab_1             conda-forge
  py-rattler                        0.25.0        py310h70157a2_2          conda-forge
  pyarrow                           25.0.0        py313h78bf25f_0          conda-forge
  pyarrow-core                      25.0.0        py313h98bfbea_0_cpu      conda-forge
  pybind11-abi                      11            hc364b38_1               conda-forge
  pycosat                           0.6.6         py313h07c4f96_4          conda-forge
  pycparser                         3.0           pyhcf101f3_0             conda-forge
  pydantic                          2.13.4        pyhcf101f3_0             conda-forge
  pydantic-core                     2.46.4        py313h843e2db_0          conda-forge
  pygments                          2.20.0        pyhd8ed1ab_0             conda-forge
  pyjwt                             2.13.0        pyhcf101f3_0             conda-forge
  pyparsing                         3.3.2         pyhcf101f3_0             conda-forge
  pyproject_hooks                   1.2.0         pyhd8ed1ab_1             conda-forge
  pysocks                           1.7.1         pyha55dd90_7             conda-forge
  pytables                          3.11.1        py313h2669098_5          conda-forge
  python                            3.13.14       h6add32d_100_cp313       conda-forge
  python-build                      1.5.0         pyhc364b38_0             conda-forge
  python-dateutil                   2.9.0.post0   pyhe01879c_2             conda-forge
  python-fastjsonschema             2.22.1        pyhcf101f3_0             conda-forge
  python-gil                        3.13.14       h4df99d1_100             conda-forge
  python-installer                  1.0.1         pyh332efcf_0             conda-forge
  python-json-logger                4.1.0         pyhd8ed1ab_0             conda-forge
  python-tzdata                     2026.3        pyhd8ed1ab_0             conda-forge
  python_abi                        3.13          8_cp313                  conda-forge
  pyyaml                            6.0.3         py313h3dea7bd_1          conda-forge
  pyzmq                             27.1.0        py312hda471dd_3          conda-forge
  qhull                             2020.2        h434a139_5               conda-forge
  r-askpass                         1.2.1         r45h54b55ab_1            conda-forge
  r-assertthat                      0.2.1         r45hc72bb7e_6            conda-forge
  r-backports                       1.5.1         r45h54b55ab_0            conda-forge
  r-base                            4.5.3         h502d0c9_3               conda-forge
  r-base64enc                       0.1_6         r45h54b55ab_0            conda-forge
  r-bit                             4.6.0         r45h54b55ab_1            conda-forge
  r-bit64                           4.8.2         r45h54b55ab_0            conda-forge
  r-bitops                          1.0_9         r45h54b55ab_1            conda-forge
  r-blob                            1.3.0         r45hc72bb7e_0            conda-forge
  r-brew                            1.0_10        r45hc72bb7e_2            conda-forge
  r-brio                            1.1.5         r45h54b55ab_2            conda-forge
  r-broom                           1.0.13        r45hc72bb7e_0            conda-forge
  r-bslib                           0.11.0        r45hc72bb7e_0            conda-forge
  r-cachem                          1.1.0         r45h54b55ab_2            conda-forge
  r-callr                           3.7.6         r45hc72bb7e_2            conda-forge
  r-caret                           7.0_1         r45h54b55ab_0            conda-forge
  r-cellranger                      1.1.0         r45hc72bb7e_1008         conda-forge
  r-class                           7.3_23        r45h54b55ab_1            conda-forge
  r-cli                             3.6.6         r45h3697838_0            conda-forge
  r-cliapp                          0.1.2         r45hc72bb7e_2            conda-forge
  r-clipr                           0.8.1         r45hc72bb7e_0            conda-forge
  r-clock                           0.7.4         r45h3697838_0            conda-forge
  r-codetools                       0.2_20        r45hc72bb7e_2            conda-forge
  r-colorspace                      2.1_3         r45h54b55ab_0            conda-forge
  r-commonmark                      2.0.0         r45h54b55ab_1            conda-forge
  r-conflicted                      1.2.0         r45h785f33e_3            conda-forge
  r-cpp11                           0.5.5         r45h785f33e_0            conda-forge
  r-crayon                          1.5.3         r45hc72bb7e_2            conda-forge
  r-credentials                     2.0.3         r45hc72bb7e_1            conda-forge
  r-curl                            7.1.0         r45h10955f1_0            conda-forge
  r-data.table                      1.18.4        r45h1c8cec4_0            conda-forge
  r-dbi                             1.3.0         r45hc72bb7e_0            conda-forge
  r-dbplyr                          2.6.0         r45hc72bb7e_0            conda-forge
  r-desc                            1.4.3         r45hc72bb7e_2            conda-forge
  r-devtools                        2.5.2         r45hc72bb7e_0            conda-forge
  r-diagram                         1.6.5         r45ha770c72_4            conda-forge
  r-dials                           1.4.4         r45hc72bb7e_0            conda-forge
  r-dicedesign                      1.10          r45h54b55ab_2            conda-forge
  r-diffobj                         0.3.8         r45h54b55ab_0            conda-forge
  r-digest                          0.6.39        r45h3697838_0            conda-forge
  r-downlit                         0.4.5         r45hc72bb7e_0            conda-forge
  r-dplyr                           1.2.1         r45h3697838_0            conda-forge
  r-dtplyr                          1.3.3         r45hc72bb7e_0            conda-forge
  r-e1071                           1.7_17        r45h3697838_0            conda-forge
  r-ellipsis                        0.3.3         r45h54b55ab_0            conda-forge
  r-evaluate                        1.0.5         r45hc72bb7e_1            conda-forge
  r-fansi                           1.0.7         r45h54b55ab_0            conda-forge
  r-farver                          2.1.2         r45h3697838_2            conda-forge
  r-fastmap                         1.2.0         r45h3697838_2            conda-forge
  r-filelock                        1.0.3         r45h54b55ab_2            conda-forge
  r-fontawesome                     0.5.3         r45hc72bb7e_1            conda-forge
  r-forcats                         1.0.1         r45hc72bb7e_0            conda-forge
  r-foreach                         1.5.2         r45hc72bb7e_4            conda-forge
  r-forecast                        9.0.2         r45hf1899b2_0            conda-forge
  r-fracdiff                        1.5_4         r45h7b2432b_0            conda-forge
  r-fs                              2.1.0         r45h3697838_0            conda-forge
  r-furrr                           0.4.0         r45hc72bb7e_0            conda-forge
  r-future                          1.75.0        r45hc72bb7e_0            conda-forge
  r-future.apply                    1.20.2        r45hc72bb7e_0            conda-forge
  r-gargle                          1.6.1         r45h785f33e_0            conda-forge
  r-gaupro                          0.2.17        r45h3704496_0            conda-forge
  r-generics                        0.1.4         r45hc72bb7e_1            conda-forge
  r-gert                            2.4.0         r45h5e22a44_0            conda-forge
  r-ggplot2                         4.0.3         r45h785f33e_0            conda-forge
  r-gh                              1.6.1         r45hc72bb7e_0            conda-forge
  r-gitcreds                        0.1.2         r45hc72bb7e_4            conda-forge
  r-globals                         0.19.1        r45hc72bb7e_0            conda-forge
  r-glue                            1.8.1         r45h54b55ab_0            conda-forge
  r-googledrive                     2.1.2         r45hc72bb7e_1            conda-forge
  r-googlesheets4                   1.1.2         r45h785f33e_1            conda-forge
  r-gower                           1.0.2         r45h54b55ab_0            conda-forge
  r-gtable                          0.3.6         r45hc72bb7e_1            conda-forge
  r-hardhat                         1.4.3         r45hc72bb7e_0            conda-forge
  r-haven                           2.5.5         r45h6d565e7_1            conda-forge
  r-hexbin                          1.28.5        r45heaba542_1            conda-forge
  r-highr                           0.12          r45hc72bb7e_0            conda-forge
  r-hms                             1.1.4         r45hc72bb7e_0            conda-forge
  r-htmltools                       0.5.9         r45h3697838_0            conda-forge
  r-htmlwidgets                     1.6.4         r45h785f33e_4            conda-forge
  r-httpuv                          1.6.17        r45h6d565e7_0            conda-forge
  r-httr                            1.4.8         r45hc72bb7e_0            conda-forge
  r-httr2                           1.3.0         r45hc72bb7e_0            conda-forge
  r-ids                             1.0.1         r45hc72bb7e_5            conda-forge
  r-infer                           1.1.0         r45hc72bb7e_0            conda-forge
  r-ini                             0.3.1         r45hc72bb7e_1007         conda-forge
  r-ipred                           0.9_15        r45h54b55ab_2            conda-forge
  r-irdisplay                       1.1           r45hd8ed1ab_4            conda-forge
  r-irkernel                        1.3.2         r45h785f33e_3            conda-forge
  r-isoband                         0.3.0         r45h3697838_0            conda-forge
  r-iterators                       1.0.14        r45hc72bb7e_4            conda-forge
  r-jquerylib                       0.1.4         r45hc72bb7e_4            conda-forge
  r-jsonlite                        2.0.0         r45h54b55ab_1            conda-forge
  r-kernsmooth                      2.23_26       r45ha0a88a1_1            conda-forge
  r-knitr                           1.51          r45hc72bb7e_0            conda-forge
  r-labeling                        0.4.3         r45hc72bb7e_2            conda-forge
  r-later                           1.4.8         r45h3697838_0            conda-forge
  r-lattice                         0.22_9        r45h54b55ab_0            conda-forge
  r-lava                            1.9.2         r45hc72bb7e_0            conda-forge
  r-lbfgs                           1.2.1.2       r45h3697838_5            conda-forge
  r-lifecycle                       1.0.5         r45hc72bb7e_0            conda-forge
  r-listenv                         1.0.0         r45hc72bb7e_0            conda-forge
  r-lmtest                          0.9_40        r45heaba542_4            conda-forge
  r-lpsolve                         5.6.23        r45h54b55ab_1            conda-forge
  r-lubridate                       1.9.5         r45h54b55ab_0            conda-forge
  r-magrittr                        2.0.5         r45h54b55ab_0            conda-forge
  r-mass                            7.3_66        r45h54b55ab_0            conda-forge
  r-matrix                          1.7_5         r45h0e4624f_0            conda-forge
  r-memoise                         2.0.1         r45hc72bb7e_4            conda-forge
  r-mime                            0.13          r45h54b55ab_1            conda-forge
  r-miniui                          0.1.2         r45hc72bb7e_1            conda-forge
  r-mixopt                          0.1.3         r45hc72bb7e_0            conda-forge
  r-modeldata                       1.5.1         r45hc72bb7e_1            conda-forge
  r-modelenv                        0.2.0         r45hc72bb7e_1            conda-forge
  r-modelmetrics                    1.2.2.2       r45h3697838_5            conda-forge
  r-modelr                          0.1.11        r45hc72bb7e_3            conda-forge
  r-munsell                         0.5.1         r45hc72bb7e_2            conda-forge
  r-nlme                            3.1_170       r45heaba542_0            conda-forge
  r-nnet                            7.3_20        r45h54b55ab_1            conda-forge
  r-numderiv                        2016.8_1.1    r45hc72bb7e_7            conda-forge
  r-nycflights13                    1.0.2         r45h785f33e_5            conda-forge
  r-openssl                         2.4.2         r45h68c19f5_0            conda-forge
  r-otel                            0.2.0         r45hc72bb7e_1            conda-forge
  r-pak                             0.11.1        r45hc72bb7e_0            conda-forge
  r-parallelly                      1.48.0        r45h54b55ab_0            conda-forge
  r-parsnip                         1.6.0         r45hc72bb7e_0            conda-forge
  r-patchwork                       1.3.2         r45hc72bb7e_1            conda-forge
  r-pbdzmq                          0.3_14        r45hded8526_1            conda-forge
  r-pillar                          1.11.1        r45hc72bb7e_0            conda-forge
  r-pkgbuild                        1.4.8         r45hc72bb7e_1            conda-forge
  r-pkgcache                        2.2.4         r45hc72bb7e_1            conda-forge
  r-pkgconfig                       2.0.3         r45hc72bb7e_5            conda-forge
  r-pkgdown                         2.2.1         r45hc72bb7e_0            conda-forge
  r-pkgload                         1.5.3         r45hc72bb7e_0            conda-forge
  r-plyr                            1.8.9         r45h3697838_3            conda-forge
  r-praise                          1.0.0         r45hc72bb7e_1009         conda-forge
  r-prettycode                      1.1.0         r45hc72bb7e_5            conda-forge
  r-prettyunits                     1.2.0         r45hc72bb7e_2            conda-forge
  r-proc                            1.19.0.1      r45h3697838_1            conda-forge
  r-processx                        3.9.0         r45h54b55ab_0            conda-forge
  r-prodlim                         2026.03.11    r45h3697838_0            conda-forge
  r-profvis                         0.4.0         r45h54b55ab_1            conda-forge
  r-progress                        1.2.3         r45hc72bb7e_2            conda-forge
  r-progressr                       1.0.0         r45hc72bb7e_0            conda-forge
  r-promises                        1.5.0         r45hc72bb7e_1            conda-forge
  r-proxy                           0.4_29        r45h54b55ab_0            conda-forge
  r-ps                              1.9.3         r45h54b55ab_0            conda-forge
  r-purrr                           1.2.2         r45h54b55ab_0            conda-forge
  r-quadprog                        1.5_8         r45ha0a88a1_7            conda-forge
  r-quantmod                        0.4.29        r45hc72bb7e_0            conda-forge
  r-r6                              2.6.1         r45hc72bb7e_1            conda-forge
  r-ragg                            1.5.2         r45h9f1dc4d_0            conda-forge
  r-randomforest                    4.7_1.2       r45heaba542_1            conda-forge
  r-rappdirs                        0.3.4         r45h54b55ab_0            conda-forge
  r-rcmdcheck                       1.4.0         r45h785f33e_4            conda-forge
  r-rcolorbrewer                    1.1_3         r45h785f33e_4            conda-forge
  r-rcpp                            1.1.2         r45h3697838_0            conda-forge
  r-rcpparmadillo                   15.4.2_1      r45h3704496_0            conda-forge
  r-rcurl                           1.98_1.19     r45h46721d4_0            conda-forge
  r-readr                           2.2.0         r45h3697838_0            conda-forge
  r-readxl                          1.5.0         r45h10e25cc_0            conda-forge
  r-recipes                         1.3.3         r45hc72bb7e_0            conda-forge
  r-rematch                         2.0.0         r45hc72bb7e_2            conda-forge
  r-rematch2                        2.1.2         r45hc72bb7e_5            conda-forge
  r-repr                            1.1.7         r45h785f33e_2            conda-forge
  r-reprex                          2.1.1         r45hc72bb7e_2            conda-forge
  r-reshape2                        1.4.5         r45h3697838_0            conda-forge
  r-rlang                           1.3.0         r45h3697838_0            conda-forge
  r-rmarkdown                       2.31          r45hc72bb7e_0            conda-forge
  r-rodbc                           1.3_26.1      r45h54b55ab_0            conda-forge
  r-roxygen2                        8.0.0         r45h3697838_1            conda-forge
  r-rpart                           4.1.27        r45h54b55ab_0            conda-forge
  r-rprojroot                       2.1.1         r45hc72bb7e_1            conda-forge
  r-rsample                         1.3.2         r45hc72bb7e_0            conda-forge
  r-rsqlite                         3.53.3        r45h0cf2dab_0            conda-forge
  r-rstudioapi                      0.19.0        r45hc72bb7e_0            conda-forge
  r-rversions                       3.0.0         r45hc72bb7e_0            conda-forge
  r-rvest                           1.0.5         r45hc72bb7e_1            conda-forge
  r-s7                              0.2.2         r45h54b55ab_0            conda-forge
  r-sass                            0.4.10        r45h3697838_1            conda-forge
  r-scales                          1.4.0         r45hc72bb7e_1            conda-forge
  r-selectr                         0.6_0         r45hc72bb7e_0            conda-forge
  r-sessioninfo                     1.2.4         r45hc72bb7e_0            conda-forge
  r-sfd                             0.1.0         r45hc72bb7e_2            conda-forge
  r-shape                           1.4.6.1       r45ha770c72_2            conda-forge
  r-shiny                           1.14.0        r45h785f33e_0            conda-forge
  r-slider                          0.3.3         r45h3697838_0            conda-forge
  r-sourcetools                     0.1.7_2       r45h3697838_0            conda-forge
  r-sparsevctrs                     0.3.6         r45h54b55ab_0            conda-forge
  r-splitfngr                       0.1.2         r45hc72bb7e_0            conda-forge
  r-squarem                         2026.1        r45hc72bb7e_0            conda-forge
  r-stringi                         1.8.7         r45h3d52c89_2            conda-forge
  r-stringr                         1.6.0         r45h785f33e_0            conda-forge
  r-survival                        3.8_9         r45h54b55ab_0            conda-forge
  r-sys                             3.4.3         r45h54b55ab_1            conda-forge
  r-systemfonts                     1.3.2         r45h74f4acd_0            conda-forge
  r-tailor                          0.1.0         r45hc72bb7e_1            conda-forge
  r-testthat                        3.3.2         r45h3697838_0            conda-forge
  r-textshaping                     1.0.5         r45h74f4acd_0            conda-forge
  r-tibble                          3.3.1         r45h54b55ab_0            conda-forge
  r-tidymodels                      1.4.1         r45h785f33e_1            conda-forge
  r-tidyr                           1.3.2         r45h3697838_0            conda-forge
  r-tidyselect                      1.2.1         r45hc72bb7e_2            conda-forge
  r-tidyverse                       2.0.0         r45h785f33e_3            conda-forge
  r-timechange                      0.4.0         r45h3697838_0            conda-forge
  r-timedate                        4052.112      r45hc72bb7e_0            conda-forge
  r-tinytex                         0.60          r45hc72bb7e_0            conda-forge
  r-tseries                         0.10_62       r45ha0a88a1_0            conda-forge
  r-ttr                             0.24.4        r45h54b55ab_2            conda-forge
  r-tune                            2.1.0         r45hc72bb7e_0            conda-forge
  r-tzdb                            0.5.0         r45h3697838_2            conda-forge
  r-urca                            1.3_4         r45heaba542_2            conda-forge
  r-urlchecker                      2.0.0         r45hc72bb7e_0            conda-forge
  r-usethis                         3.2.1         r45hc72bb7e_1            conda-forge
  r-utf8                            1.2.6         r45h54b55ab_1            conda-forge
  r-uuid                            1.2_2         r45h54b55ab_0            conda-forge
  r-vctrs                           0.7.3         r45h3697838_0            conda-forge
  r-viridislite                     0.4.3         r45hc72bb7e_0            conda-forge
  r-vroom                           1.7.1         r45h3697838_0            conda-forge
  r-waldo                           0.6.2         r45hc72bb7e_1            conda-forge
  r-warp                            0.2.3         r45h54b55ab_0            conda-forge
  r-whisker                         0.4.1         r45hc72bb7e_3            conda-forge
  r-withr                           3.0.3         r45hc72bb7e_0            conda-forge
  r-workflows                       1.3.0         r45hc72bb7e_1            conda-forge
  r-workflowsets                    1.1.1         r45h785f33e_1            conda-forge
  r-xfun                            0.60          r45h54b55ab_0            conda-forge
  r-xml2                            1.6.0         r45he78afff_0            conda-forge
  r-xopen                           1.0.1         r45hc72bb7e_2            conda-forge
  r-xtable                          1.8_8         r45hc72bb7e_0            conda-forge
  r-xts                             0.14.2        r45h54b55ab_0            conda-forge
  r-yaml                            2.3.12        r45h54b55ab_0            conda-forge
  r-yardstick                       1.4.0         r45h54b55ab_0            conda-forge
  r-zip                             3.0.1         r45h54b55ab_0            conda-forge
  r-zoo                             1.8_15        r45h54b55ab_0            conda-forge
  rav1e                             0.8.1         h1fbca29_0               conda-forge
  re2                               2025.11.05    h94463f1_2               conda-forge
  readline                          8.3           h853b02a_0               conda-forge
  referencing                       0.37.0        pyhcf101f3_0             conda-forge
  reproc                            14.2.7.post0  hb03c661_1               conda-forge
  reproc-cpp                        14.2.7.post0  hecca717_1               conda-forge
  requests                          2.34.2        pyhcf101f3_0             conda-forge
  rfc3339-validator                 0.1.4         pyhd8ed1ab_1             conda-forge
  rfc3986-validator                 0.1.1         pyh9f0ad1d_0             conda-forge
  rfc3987-syntax                    1.1.0         pyhe01879c_1             conda-forge
  rpds-py                           2026.6.3      py313hafbe609_0          conda-forge
  rpy2                              3.6.7         py313r45h269ec90_0       conda-forge
  ruamel.yaml                       0.18.17       py313h54dd161_2          conda-forge
  ruamel.yaml.clib                  0.2.15        py313h54dd161_1          conda-forge
  s2n                               1.7.5         h7e3ee7f_1               conda-forge
  scikit-image                      0.26.0        np2py313hb172dc5_0       conda-forge
  scikit-learn                      1.9.0         np2py313h16d504d_0       conda-forge
  scipy                             1.18.0        py313h4b8bb8b_0          conda-forge
  seaborn                           0.13.2        hd8ed1ab_3               conda-forge
  seaborn-base                      0.13.2        pyhd8ed1ab_3             conda-forge
  sed                               4.10          h19d0853_0               conda-forge
  send2trash                        2.1.0         pyha191276_1             conda-forge
  setuptools                        83.0.0        pyh332efcf_0             conda-forge
  simdjson                          4.6.4         hb700be7_0               conda-forge
  simpervisor                       1.0.0         pyhd8ed1ab_1             conda-forge
  six                               1.17.0        pyhe01879c_1             conda-forge
  smmap                             5.0.3         pyhcf101f3_1             conda-forge
  snappy                            1.2.2         h03e3b7b_1               conda-forge
  sniffio                           1.3.1         pyhd8ed1ab_2             conda-forge
  sortedcontainers                  2.4.0         pyhd8ed1ab_1             conda-forge
  soupsieve                         2.9.1         pyhd8ed1ab_0             conda-forge
  spdlog                            1.17.0        hab81395_1               conda-forge
  sqlalchemy                        2.0.51        py313h54dd161_0          conda-forge
  stack_data                        0.6.3         pyhd8ed1ab_1             conda-forge
  statsmodels                       0.14.6        py313h29aa505_0          conda-forge
  svt-av1                           4.2.0         hecca717_0               conda-forge
  sympy                             1.14.0        pyh2585a3b_106           conda-forge
  sysroot_linux-64                  2.39          hc4b9eeb_6               conda-forge
  tblib                             3.2.2         pyhcf101f3_0             conda-forge
  terminado                         0.18.1        pyhc90fa1f_1             conda-forge
  threadpoolctl                     3.6.0         pyhecae5ae_0             conda-forge
  tifffile                          2026.7.14     pyhd8ed1ab_0             conda-forge
  tinycss2                          1.4.0         pyhd8ed1ab_0             conda-forge
  tk                                8.6.13        noxft_hd70dff1_3         conda-forge
  tktable                           2.10          h5a7a40f_8               conda-forge
  tomli                             2.4.1         pyhcf101f3_0             conda-forge
  tomli-w                           1.2.0         pyhd8ed1ab_0             conda-forge
  toolz                             1.1.0         pyhd8ed1ab_1             conda-forge
  tornado                           6.5.7         py313h07c4f96_0          conda-forge
  tqdm                              4.70.0        pyh8f84b5b_0             conda-forge
  traitlets                         5.15.1        pyhcf101f3_0             conda-forge
  truststore                        0.10.4        pyhcf101f3_0             conda-forge
  typing-extensions                 4.16.0        h69aa097_0               conda-forge
  typing-inspection                 0.4.2         pyhcf101f3_2             conda-forge
  typing_extensions                 4.16.0        pyhcf101f3_0             conda-forge
  typing_utils                      0.1.0         pyhd8ed1ab_1             conda-forge
  tzdata                            2026c         h151e31d_0               conda-forge
  tzlocal                           5.4.4         pyh8f84b5b_0             conda-forge
  unearth                           0.18.2        pyhd8ed1ab_0             conda-forge
  unixodbc                          2.3.14        h69e2008_0               conda-forge
  uri-template                      1.3.0         pyhd8ed1ab_1             conda-forge
  urllib3                           2.7.0         pyhd8ed1ab_0             conda-forge
  wcwidth                           0.8.2         pyhd8ed1ab_0             conda-forge
  webcolors                         25.10.0       pyhd8ed1ab_0             conda-forge
  webencodings                      0.5.1         pyhd8ed1ab_3             conda-forge
  websocket-client                  1.9.0         pyhd8ed1ab_0             conda-forge
  widgetsnbextension                4.0.15        pyhd8ed1ab_0             conda-forge
  xlrd                              2.0.2         pyhd8ed1ab_0             conda-forge
  xorg-libice                       1.1.2         hb9d3cd8_0               conda-forge
  xorg-libsm                        1.2.6         he73a12e_0               conda-forge
  xorg-libx11                       1.8.13        he1eb515_0               conda-forge
  xorg-libxau                       1.0.12        hb03c661_1               conda-forge
  xorg-libxdmcp                     1.1.5         hb03c661_1               conda-forge
  xorg-libxext                      1.3.7         hb03c661_0               conda-forge
  xorg-libxrender                   0.9.12        hb9d3cd8_0               conda-forge
  xorg-libxt                        1.3.1         hb9d3cd8_0               conda-forge
  xyzservices                       2026.3.0      pyhd8ed1ab_0             conda-forge
  yaml                              0.2.5         h280c20c_3               conda-forge
  yaml-cpp                          0.8.0         h3f2d84a_0               conda-forge
  yarl                              1.24.5        py313h3dea7bd_0          conda-forge
  zeromq                            4.3.5         h09e67af_11              conda-forge
  zfp                               1.0.1         h909a3a2_5               conda-forge
  zict                              3.0.0         pyhd8ed1ab_1             conda-forge
  zipp                              4.1.0         pyhcf101f3_0             conda-forge
  zlib                              1.3.2         h25fd6f3_2               conda-forge
  zlib-ng                           2.3.3         hceb46e0_1               conda-forge
  zstandard                         0.25.0        py313h54dd161_1          conda-forge
  zstd                              1.5.7         hb78ec9c_6               conda-forge
```

## Apt Packages

`apt list --installed`:

```text
WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
adduser/now 3.137ubuntu1 all [installed,local]
apt/now 2.8.3 amd64 [installed,local]
base-files/now 13ubuntu10.4 amd64 [installed,local]
base-passwd/now 3.6.3build1 amd64 [installed,local]
bash/now 5.2.21-2ubuntu4 amd64 [installed,local]
binutils-common/now 2.42-4ubuntu2.10 amd64 [installed,local]
binutils-x86-64-linux-gnu/now 2.42-4ubuntu2.10 amd64 [installed,local]
binutils/now 2.42-4ubuntu2.10 amd64 [installed,local]
bsdutils/now 1:2.39.3-9ubuntu6.5 amd64 [installed,local]
build-essential/now 12.10ubuntu1 amd64 [installed,local]
bzip2/now 1.0.8-5.1build0.1 amd64 [installed,local]
ca-certificates/now 20260601~24.04.1 all [installed,local]
cm-super-minimal/now 0.3.4-17 all [installed,local]
cm-super/now 0.3.4-17 all [installed,local]
coreutils/now 9.4-3ubuntu6.2 amd64 [installed,local]
cpp-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
cpp-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
cpp-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
cpp/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
curl/now 8.5.0-2ubuntu10.11 amd64 [installed,local]
dash/now 0.5.12-6ubuntu5 amd64 [installed,local]
debconf/now 1.5.86ubuntu1 all [installed,local]
debianutils/now 5.17build1 amd64 [installed,local]
diffutils/now 1:3.10-1build1 amd64 [installed,local]
dpkg-dev/now 1.22.6ubuntu6.6 all [installed,local]
dpkg/now 1.22.6ubuntu6.6 amd64 [installed,local]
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
g++-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
g++-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
g++-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
g++/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc-13-base/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-14-base/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
gcc-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gfortran-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gfortran-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gfortran-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gfortran/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
ghostscript/now 10.02.1~dfsg1-0ubuntu7.8 amd64 [installed,local]
git-man/now 1:2.43.0-1ubuntu7.3 all [installed,local]
git/now 1:2.43.0-1ubuntu7.3 amd64 [installed,local]
gpgv/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
grep/now 3.11-4build1 amd64 [installed,local]
gzip/now 1.12-1ubuntu3.2 amd64 [installed,local]
hostname/now 3.23+nmu2ubuntu2 amd64 [installed,local]
init-system-helpers/now 1.66ubuntu1 all [installed,local]
less/now 590-2ubuntu2.1 amd64 [installed,local]
libacl1/now 2.3.2-1build1.1 amd64 [installed,local]
libaom3/now 3.8.2-2ubuntu0.1 amd64 [installed,local]
libapache-pom-java/now 29-2 all [installed,local]
libapparmor1/now 4.0.1really4.0.1-0ubuntu0.24.04.7 amd64 [installed,local]
libapt-pkg6.0t64/now 2.8.3 amd64 [installed,local]
libasan8/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libasound2-data/now 1.2.11-1ubuntu0.3 all [installed,local]
libasound2t64/now 1.2.11-1ubuntu0.3 amd64 [installed,local]
libass9/now 1:0.17.1-2build1 amd64 [installed,local]
libassuan0/now 2.5.6-1build1 amd64 [installed,local]
libasyncns0/now 0.8-6build4 amd64 [installed,local]
libatomic1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libattr1/now 1:2.5.2-1build1.1 amd64 [installed,local]
libaudit-common/now 1:3.1.2-2.1build1.1 all [installed,local]
libaudit1/now 1:3.1.2-2.1build1.1 amd64 [installed,local]
libavahi-client3/now 0.8-13ubuntu6.2 amd64 [installed,local]
libavahi-common-data/now 0.8-13ubuntu6.2 amd64 [installed,local]
libavahi-common3/now 0.8-13ubuntu6.2 amd64 [installed,local]
libavc1394-0/now 0.5.4-5build3 amd64 [installed,local]
libavcodec60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavdevice60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavfilter9/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavformat60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavutil58/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libbinutils/now 2.42-4ubuntu2.10 amd64 [installed,local]
libblas3/now 3.12.0-3build1.1 amd64 [installed,local]
libblkid1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libbluray2/now 1:1.3.4-1build1 amd64 [installed,local]
libbrotli1/now 1.1.0-2build2 amd64 [installed,local]
libbs2b0/now 3.1.0+dfsg-7build1 amd64 [installed,local]
libbsd0/now 0.12.1-1build1.1 amd64 [installed,local]
libbz2-1.0/now 1.0.8-5.1build0.1 amd64 [installed,local]
libc-bin/now 2.39-0ubuntu8.8 amd64 [installed,local]
libc-dev-bin/now 2.39-0ubuntu8.8 amd64 [installed,local]
libc6-dev/now 2.39-0ubuntu8.8 amd64 [installed,local]
libc6/now 2.39-0ubuntu8.8 amd64 [installed,local]
libcaca0/now 0.99.beta20-4ubuntu0.2 amd64 [installed,local]
libcairo-gobject2/now 1.18.0-3build1 amd64 [installed,local]
libcairo2/now 1.18.0-3build1 amd64 [installed,local]
libcap-ng0/now 0.8.4-2build2 amd64 [installed,local]
libcap2/now 1:2.66-5ubuntu2.4 amd64 [installed,local]
libcbor0.10/now 0.10.2-1.2ubuntu2 amd64 [installed,local]
libcc1-0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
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
libctf-nobfd0/now 2.42-4ubuntu2.10 amd64 [installed,local]
libctf0/now 2.42-4ubuntu2.10 amd64 [installed,local]
libcups2t64/now 2.4.7-1.2ubuntu7.14 amd64 [installed,local]
libcurl3t64-gnutls/now 8.5.0-2ubuntu10.11 amd64 [installed,local]
libcurl4t64/now 8.5.0-2ubuntu10.11 amd64 [installed,local]
libdatrie1/now 0.2.13-3build1 amd64 [installed,local]
libdav1d7/now 1.4.1-1build1 amd64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-7 amd64 [installed,local]
libdbus-1-3/now 1.14.10-4ubuntu4.1 amd64 [installed,local]
libdc1394-25/now 2.2.6-4build1 amd64 [installed,local]
libdebconfclient0/now 0.271ubuntu3 amd64 [installed,local]
libdecor-0-0/now 0.2.2-1build2 amd64 [installed,local]
libdeflate0/now 1.19-1build1.1 amd64 [installed,local]
libdpkg-perl/now 1.22.6ubuntu6.6 all [installed,local]
libdrm-amdgpu1/now 2.4.125-1ubuntu0.1~24.04.2 amd64 [installed,local]
libdrm-common/now 2.4.125-1ubuntu0.1~24.04.2 all [installed,local]
libdrm-intel1/now 2.4.125-1ubuntu0.1~24.04.2 amd64 [installed,local]
libdrm2/now 2.4.125-1ubuntu0.1~24.04.2 amd64 [installed,local]
libedit2/now 3.1-20230828-1build1 amd64 [installed,local]
libelf1t64/now 0.190-1.1ubuntu0.1 amd64 [installed,local]
liberror-perl/now 0.17029-2 all [installed,local]
libexpat1/now 2.6.1-2ubuntu0.4 amd64 [installed,local]
libext2fs2t64/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libffi8/now 3.4.6-1build1 amd64 [installed,local]
libfftw3-double3/now 3.3.10-1ubuntu3 amd64 [installed,local]
libfido2-1/now 1.14.0-1build3 amd64 [installed,local]
libflac12t64/now 1.4.3+ds-2.1ubuntu2 amd64 [installed,local]
libflite1/now 2.2-6build3 amd64 [installed,local]
libfontbox-java/now 1:1.8.16-5 all [installed,local]
libfontconfig1/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
libfontenc1/now 1:1.1.8-1build1 amd64 [installed,local]
libfreetype6/now 2.13.2+dfsg-1ubuntu0.1 amd64 [installed,local]
libfribidi0/now 1.0.13-3build1 amd64 [installed,local]
libgbm1/now 25.2.8-0ubuntu0.24.04.2 amd64 [installed,local]
libgcc-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libgcc-s1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgcrypt20/now 1.10.3-2ubuntu0.1 amd64 [installed,local]
libgd3/now 2.3.3-9ubuntu5 amd64 [installed,local]
libgdbm-compat4t64/now 1.23-5.1build1 amd64 [installed,local]
libgdbm6t64/now 1.23-5.1build1 amd64 [installed,local]
libgdk-pixbuf-2.0-0/now 2.42.10+dfsg-3ubuntu3.3 amd64 [installed,local]
libgdk-pixbuf2.0-common/now 2.42.10+dfsg-3ubuntu3.3 all [installed,local]
libgfortran-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libgfortran5/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgl1-mesa-dri/now 25.2.8-0ubuntu0.24.04.2 amd64 [installed,local]
libgl1/now 1.7.0-1build1 amd64 [installed,local]
libglib2.0-0t64/now 2.80.0-6ubuntu3.8 amd64 [installed,local]
libglvnd0/now 1.7.0-1build1 amd64 [installed,local]
libglx-mesa0/now 25.2.8-0ubuntu0.24.04.2 amd64 [installed,local]
libglx0/now 1.7.0-1build1 amd64 [installed,local]
libgme0/now 0.6.3-7build1 amd64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-2ubuntu6.1 amd64 [installed,local]
libgnutls30t64/now 3.8.3-1.1ubuntu3.6 amd64 [installed,local]
libgomp1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgpg-error0/now 1.47-3build2.1 amd64 [installed,local]
libgprofng0/now 2.42-4ubuntu2.10 amd64 [installed,local]
libgraphite2-3/now 1.3.14-2ubuntu0.24.04.1 amd64 [installed,local]
libgs-common/now 10.02.1~dfsg1-0ubuntu7.8 all [installed,local]
libgs10-common/now 10.02.1~dfsg1-0ubuntu7.8 all [installed,local]
libgs10/now 10.02.1~dfsg1-0ubuntu7.8 amd64 [installed,local]
libgsm1/now 1.0.22-1build1 amd64 [installed,local]
libgssapi-krb5-2/now 1.20.1-6ubuntu2.7 amd64 [installed,local]
libharfbuzz0b/now 8.3.0-2build2 amd64 [installed,local]
libheif-plugin-aomdec/now 1.17.6-1ubuntu4.6 amd64 [installed,local]
libheif1/now 1.17.6-1ubuntu4.6 amd64 [installed,local]
libhogweed6t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libhwasan0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libhwy1t64/now 1.0.7-8.1build1 amd64 [installed,local]
libice6/now 2:1.0.10-1build3 amd64 [installed,local]
libicu74/now 74.2-1ubuntu3.1 amd64 [installed,local]
libidn12/now 1.42-1ubuntu0.1 amd64 [installed,local]
libidn2-0/now 2.3.7-2build1.1 amd64 [installed,local]
libiec61883-0/now 1.2.0-6build1 amd64 [installed,local]
libijs-0.35/now 0.35-15.1build1 amd64 [installed,local]
libisl23/now 0.26-3build1.1 amd64 [installed,local]
libitm1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libjack-jackd2-0/now 1.9.21~dfsg-3ubuntu3 amd64 [installed,local]
libjansson4/now 2.14-2build2 amd64 [installed,local]
libjbig0/now 2.1-6.1ubuntu2 amd64 [installed,local]
libjbig2dec0/now 0.20-1ubuntu0.24.04.1 amd64 [installed,local]
libjpeg-turbo8/now 2.1.5-2ubuntu2 amd64 [installed,local]
libjpeg8/now 8c-2ubuntu11 amd64 [installed,local]
libjxl0.7/now 0.7.0-10.2ubuntu6.1 amd64 [installed,local]
libk5crypto3/now 1.20.1-6ubuntu2.7 amd64 [installed,local]
libkeyutils1/now 1.6.3-3build1 amd64 [installed,local]
libkpathsea6/now 2023.20230311.66589-9build3 amd64 [installed,local]
libkrb5-3/now 1.20.1-6ubuntu2.7 amd64 [installed,local]
libkrb5support0/now 1.20.1-6ubuntu2.7 amd64 [installed,local]
liblapack3/now 3.12.0-3build1.1 amd64 [installed,local]
liblcms2-2/now 2.14-2ubuntu0.1 amd64 [installed,local]
libldap2/now 2.6.10+dfsg-0ubuntu0.24.04.1 amd64 [installed,local]
liblerc4/now 4.0.0+ds-4ubuntu2 amd64 [installed,local]
liblilv-0-0/now 0.24.22-1build1 amd64 [installed,local]
libllvm20/now 1:20.1.2-0ubuntu1~24.04.3 amd64 [installed,local]
liblsan0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
liblua5.4-0/now 5.4.6-3build2 amd64 [installed,local]
liblz4-1/now 1.9.4-1build1.1 amd64 [installed,local]
liblzma5/now 5.6.1+really5.4.5-1ubuntu0.3 amd64 [installed,local]
libmbedcrypto7t64/now 2.28.8-1 amd64 [installed,local]
libmd0/now 1.1.0-2build1.1 amd64 [installed,local]
libmount1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libmp3lame0/now 3.100-6build1 amd64 [installed,local]
libmpc3/now 1.3.1-1build1.1 amd64 [installed,local]
libmpfr6/now 4.2.1-1build1.1 amd64 [installed,local]
libmpg123-0t64/now 1.32.5-1ubuntu1.1 amd64 [installed,local]
libmysofa1/now 1.3.2+dfsg-2ubuntu2 amd64 [installed,local]
libncursesw6/now 6.4+20240113-1ubuntu2.1 amd64 [installed,local]
libnettle8t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libnghttp2-14/now 1.59.0-1ubuntu0.4 amd64 [installed,local]
libnorm1t64/now 1.5.9+dfsg-3.1build1 amd64 [installed,local]
libnpth0t64/now 1.6-3.1build1 amd64 [installed,local]
libnuma1/now 2.0.18-1ubuntu0.24.04.1 amd64 [installed,local]
libogg0/now 1.3.5-3build1 amd64 [installed,local]
libopenal-data/now 1:1.23.1-4build1 all [installed,local]
libopenal1/now 1:1.23.1-4build1 amd64 [installed,local]
libopenjp2-7/now 2.5.0-2ubuntu0.5 amd64 [installed,local]
libopenmpt0t64/now 0.7.3-1.1build3 amd64 [installed,local]
libopus0/now 1.4-1build1 amd64 [installed,local]
libp11-kit0/now 0.25.3-4ubuntu2.1 amd64 [installed,local]
libpam-modules-bin/now 1.5.3-5ubuntu5.6 amd64 [installed,local]
libpam-modules/now 1.5.3-5ubuntu5.6 amd64 [installed,local]
libpam-runtime/now 1.5.3-5ubuntu5.6 all [installed,local]
libpam0g/now 1.5.3-5ubuntu5.6 amd64 [installed,local]
libpango-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangocairo-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangoft2-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpaper-utils/now 1.1.29build1 amd64 [installed,local]
libpaper1/now 1.1.29build1 amd64 [installed,local]
libpciaccess0/now 0.17-3ubuntu0.24.04.2 amd64 [installed,local]
libpcre2-8-0/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpdfbox-java/now 1:1.8.16-5 all [installed,local]
libperl5.38t64/now 5.38.2-3.2ubuntu0.3 amd64 [installed,local]
libpgm-5.3-0t64/now 5.3.128~dfsg-2.1build1 amd64 [installed,local]
libpixman-1-0/now 0.42.2-1build1 amd64 [installed,local]
libplacebo338/now 6.338.2-2build1 amd64 [installed,local]
libpng16-16t64/now 1.6.43-5ubuntu0.6 amd64 [installed,local]
libpocketsphinx3/now 0.8.0+real5prealpha+1-15ubuntu5 amd64 [installed,local]
libpostproc57/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libpotrace0/now 1.16-2build1 amd64 [installed,local]
libproc2-0/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
libpsl5t64/now 0.21.2-1.1build1 amd64 [installed,local]
libptexenc1/now 2023.20230311.66589-9build3 amd64 [installed,local]
libpulse0/now 1:16.1+dfsg1-2ubuntu10.1 amd64 [installed,local]
libpython3-stdlib/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
libpython3.12-minimal/now 3.12.3-1ubuntu0.15 amd64 [installed,local]
libpython3.12-stdlib/now 3.12.3-1ubuntu0.15 amd64 [installed,local]
libquadmath0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
librabbitmq4/now 0.11.0-1ubuntu0.1 amd64 [installed,local]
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
libsframe1/now 2.42-4ubuntu2.10 amd64 [installed,local]
libsharpyuv0/now 1.3.2-0.4build3 amd64 [installed,local]
libshine3/now 3.1.1-2build1 amd64 [installed,local]
libslang2/now 2.3.3-3build2 amd64 [installed,local]
libsm6/now 2:1.2.3-1build3 amd64 [installed,local]
libsmartcols1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libsnappy1v5/now 1.1.10-1build1 amd64 [installed,local]
libsndfile1/now 1.2.2-1ubuntu5.24.04.1 amd64 [installed,local]
libsndio7.0/now 1.9.0-0.3build3 amd64 [installed,local]
libsodium23/now 1.0.18-1ubuntu0.24.04.1 amd64 [installed,local]
libsord-0-0/now 0.16.16-2build1 amd64 [installed,local]
libsoxr0/now 0.1.3-4build3 amd64 [installed,local]
libspeex1/now 1.2.1-2ubuntu2.24.04.1 amd64 [installed,local]
libsphinxbase3t64/now 0.8+5prealpha+1-17build2 amd64 [installed,local]
libsqlite3-0/now 3.45.1-1ubuntu2.7 amd64 [installed,local]
libsratom-0-0/now 0.6.16-1build1 amd64 [installed,local]
libsrt1.5-gnutls/now 1.5.3-1build2 amd64 [installed,local]
libss2/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libssh-4/now 0.10.6-2ubuntu0.4 amd64 [installed,local]
libssh-gcrypt-4/now 0.10.6-2ubuntu0.4 amd64 [installed,local]
libssl3t64/now 3.0.13-0ubuntu3.11 amd64 [installed,local]
libstdc++-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libstdc++6/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libsvtav1enc1d1/now 1.7.0+dfsg-2build1 amd64 [installed,local]
libswresample4/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libswscale7/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libsynctex2/now 2023.20230311.66589-9build3 amd64 [installed,local]
libsystemd0/now 255.4-1ubuntu8.16 amd64 [installed,local]
libtasn1-6/now 4.19.0-3ubuntu0.24.04.2 amd64 [installed,local]
libteckit0/now 2.5.12+ds1-1 amd64 [installed,local]
libtexlua53-5/now 2023.20230311.66589-9build3 amd64 [installed,local]
libthai-data/now 0.1.29-2build1 all [installed,local]
libthai0/now 0.1.29-2build1 amd64 [installed,local]
libtheora0/now 1.1.1+dfsg.1-16.1build3 amd64 [installed,local]
libtiff6/now 4.5.1+git230720-4ubuntu2.5 amd64 [installed,local]
libtinfo6/now 6.4+20240113-1ubuntu2.1 amd64 [installed,local]
libtsan2/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libtwolame0/now 0.4.0-2build3 amd64 [installed,local]
libubsan1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libudev1/now 255.4-1ubuntu8.16 amd64 [installed,local]
libudfread0/now 1.1.2-1build1 amd64 [installed,local]
libunibreak5/now 5.1-2build1 amd64 [installed,local]
libunistring5/now 1.1-2build1.1 amd64 [installed,local]
libusb-1.0-0/now 2:1.0.27-1 amd64 [installed,local]
libuuid1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libva-drm2/now 2.20.0-2ubuntu0.2 amd64 [installed,local]
libva-x11-2/now 2.20.0-2ubuntu0.2 amd64 [installed,local]
libva2/now 2.20.0-2ubuntu0.2 amd64 [installed,local]
libvdpau1/now 1.5-2build1 amd64 [installed,local]
libvidstab1.1/now 1.1.0-2build1 amd64 [installed,local]
libvorbis0a/now 1.3.7-1build3 amd64 [installed,local]
libvorbisenc2/now 1.3.7-1build3 amd64 [installed,local]
libvorbisfile3/now 1.3.7-1build3 amd64 [installed,local]
libvpl2/now 2023.3.0-1build1 amd64 [installed,local]
libvpx9/now 1.14.0-1ubuntu2.3 amd64 [installed,local]
libvulkan1/now 1.3.275.0-1build1 amd64 [installed,local]
libwayland-client0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-cursor0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-egl1/now 1.22.0-2.1build1 amd64 [installed,local]
libwebp7/now 1.3.2-0.4build3 amd64 [installed,local]
libwebpmux3/now 1.3.2-0.4build3 amd64 [installed,local]
libx11-6/now 2:1.8.7-1build1 amd64 [installed,local]
libx11-data/now 2:1.8.7-1build1 all [installed,local]
libx11-xcb1/now 2:1.8.7-1build1 amd64 [installed,local]
libx264-164/now 2:0.164.3108+git31e19f9-1 amd64 [installed,local]
libx265-199/now 3.5-2build1 amd64 [installed,local]
libxau6/now 1:1.0.9-1build6 amd64 [installed,local]
libxaw7/now 2:1.0.14-1build2 amd64 [installed,local]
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
libxml2/now 2.9.14+dfsg-1.3ubuntu3.8 amd64 [installed,local]
libxmu6/now 2:1.1.3-3build2 amd64 [installed,local]
libxpm4/now 1:3.5.17-1ubuntu0.24.04.1 amd64 [installed,local]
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
linux-libc-dev/now 6.8.0-136.136 amd64 [installed,local]
locales/now 2.39-0ubuntu8.8 all [installed,local]
login/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
logsave/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
lto-disabled-list/now 47 all [installed,local]
make/now 4.3-4.1build2 amd64 [installed,local]
mawk/now 1.3.4.20240123-1build1 amd64 [installed,local]
media-types/now 10.1.0 all [installed,local]
mesa-libgallium/now 25.2.8-0ubuntu0.24.04.2 amd64 [installed,local]
mount/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
nano-tiny/now 7.2-2ubuntu0.2 amd64 [installed,local]
ncurses-base/now 6.4+20240113-1ubuntu2.1 all [installed,local]
ncurses-bin/now 6.4+20240113-1ubuntu2.1 amd64 [installed,local]
netbase/now 6.4 all [installed,local]
ocl-icd-libopencl1/now 2.3.2-1build1 amd64 [installed,local]
openssh-client/now 1:9.6p1-3ubuntu13.18 amd64 [installed,local]
openssl/now 3.0.13-0ubuntu3.11 amd64 [installed,local]
pandoc-data/now 3.1.3-1 all [installed,local]
pandoc/now 3.1.3+ds-2 amd64 [installed,local]
passwd/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
patch/now 2.7.6-7build3 amd64 [installed,local]
perl-base/now 5.38.2-3.2ubuntu0.3 amd64 [installed,local]
perl-modules-5.38/now 5.38.2-3.2ubuntu0.3 all [installed,local]
perl/now 5.38.2-3.2ubuntu0.3 amd64 [installed,local]
pfb2t1c2pfb/now 0.3-11build1 amd64 [installed,local]
poppler-data/now 0.4.12-1 all [installed,local]
preview-latex-style/now 13.2-1 all [installed,local]
procps/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
python3-minimal/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
python3.12-minimal/now 3.12.3-1ubuntu0.15 amd64 [installed,local]
python3.12/now 3.12.3-1ubuntu0.15 amd64 [installed,local]
python3/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
readline-common/now 8.2-4build1 all [installed,local]
rpcsvc-proto/now 1.4.2-0ubuntu7 amd64 [installed,local]
run-one/now 1.17-0ubuntu2 all [installed,local]
sed/now 4.9-2ubuntu0.24.04.1 amd64 [installed,local]
sensible-utils/now 0.0.22 all [installed,local]
shared-mime-info/now 2.4-4 amd64 [installed,local]
sudo/now 1.9.15p5-3ubuntu5.24.04.2 amd64 [installed,local]
sysvinit-utils/now 3.08-6ubuntu3 amd64 [installed,local]
t1utils/now 1.41-4build3 amd64 [installed,local]
tar/now 1.35+dfsg-3ubuntu0.4 amd64 [installed,local]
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
tzdata/now 2026b-0ubuntu0.24.04.1 all [installed,local]
ubuntu-keyring/now 2023.11.28.1 all [installed,local]
ucf/now 3.0043+nmu1 all [installed,local]
unminimize/now 0.2.1 amd64 [installed,local]
unzip/now 6.0-28ubuntu4.1 amd64 [installed,local]
util-linux/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
vim-common/now 2:9.1.0016-1ubuntu7.18 all [installed,local]
vim-tiny/now 2:9.1.0016-1ubuntu7.18 amd64 [installed,local]
wget/now 1.21.4-1ubuntu4.4 amd64 [installed,local]
x11-common/now 1:7.7+23ubuntu3 all [installed,local]
xclip/now 0.13-3 amd64 [installed,local]
xdg-utils/now 1.1.3-4.1ubuntu3 all [installed,local]
xfonts-encodings/now 1:1.0.5-0ubuntu2 all [installed,local]
xfonts-utils/now 1:7.7+6build3 amd64 [installed,local]
xkb-data/now 2.41-2ubuntu1.1 all [installed,local]
xz-utils/now 5.6.1+really5.4.5-1ubuntu0.3 amd64 [installed,local]
zlib1g/now 1:1.3.dfsg-3.1ubuntu2.1 amd64 [installed,local]
```

## R Packages

`R --version`:

```text
R version 4.5.3 (2026-03-11) -- "Reassured Reassurer"
Copyright (C) 2026 The R Foundation for Statistical Computing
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
              Package         Version
askpass       "askpass"       "1.2.1"
assertthat    "assertthat"    "0.2.1"
backports     "backports"     "1.5.1"
base          "base"          "4.5.3"
base64enc     "base64enc"     "0.1-6"
bit           "bit"           "4.6.0"
bit64         "bit64"         "4.8.2"
bitops        "bitops"        "1.0-9"
blob          "blob"          "1.3.0"
brew          "brew"          "1.0-10"
brio          "brio"          "1.1.5"
broom         "broom"         "1.0.13"
bslib         "bslib"         "0.11.0"
cachem        "cachem"        "1.1.0"
callr         "callr"         "3.7.6"
caret         "caret"         "7.0-1"
cellranger    "cellranger"    "1.1.0"
class         "class"         "7.3-23"
cli           "cli"           "3.6.6"
cliapp        "cliapp"        "0.1.2"
clipr         "clipr"         "0.8.1"
clock         "clock"         "0.7.4"
codetools     "codetools"     "0.2-20"
colorspace    "colorspace"    "2.1-3"
commonmark    "commonmark"    "2.0.0"
compiler      "compiler"      "4.5.3"
conflicted    "conflicted"    "1.2.0"
cpp11         "cpp11"         "0.5.5"
crayon        "crayon"        "1.5.3"
credentials   "credentials"   "2.0.3"
curl          "curl"          "7.1.0"
data.table    "data.table"    "1.18.4"
datasets      "datasets"      "4.5.3"
DBI           "DBI"           "1.3.0"
dbplyr        "dbplyr"        "2.6.0"
desc          "desc"          "1.4.3"
devtools      "devtools"      "2.5.2"
diagram       "diagram"       "1.6.5"
dials         "dials"         "1.4.4"
DiceDesign    "DiceDesign"    "1.10"
diffobj       "diffobj"       "0.3.8"
digest        "digest"        "0.6.39"
downlit       "downlit"       "0.4.5"
dplyr         "dplyr"         "1.2.1"
dtplyr        "dtplyr"        "1.3.3"
e1071         "e1071"         "1.7-17"
ellipsis      "ellipsis"      "0.3.3"
evaluate      "evaluate"      "1.0.5"
fansi         "fansi"         "1.0.7"
farver        "farver"        "2.1.2"
fastmap       "fastmap"       "1.2.0"
filelock      "filelock"      "1.0.3"
fontawesome   "fontawesome"   "0.5.3"
forcats       "forcats"       "1.0.1"
foreach       "foreach"       "1.5.2"
forecast      "forecast"      "9.0.2"
fracdiff      "fracdiff"      "1.5-4"
fs            "fs"            "2.1.0"
furrr         "furrr"         "0.4.0"
future        "future"        "1.75.0"
future.apply  "future.apply"  "1.20.2"
gargle        "gargle"        "1.6.1"
GauPro        "GauPro"        "0.2.17"
generics      "generics"      "0.1.4"
gert          "gert"          "2.4.0"
ggplot2       "ggplot2"       "4.0.3"
gh            "gh"            "1.6.1"
gitcreds      "gitcreds"      "0.1.2"
globals       "globals"       "0.19.1"
glue          "glue"          "1.8.1"
googledrive   "googledrive"   "2.1.2"
googlesheets4 "googlesheets4" "1.1.2"
gower         "gower"         "1.0.2"
graphics      "graphics"      "4.5.3"
grDevices     "grDevices"     "4.5.3"
grid          "grid"          "4.5.3"
gtable        "gtable"        "0.3.6"
hardhat       "hardhat"       "1.4.3"
haven         "haven"         "2.5.5"
hexbin        "hexbin"        "1.28.5"
highr         "highr"         "0.12"
hms           "hms"           "1.1.4"
htmltools     "htmltools"     "0.5.9"
htmlwidgets   "htmlwidgets"   "1.6.4"
httpuv        "httpuv"        "1.6.17"
httr          "httr"          "1.4.8"
httr2         "httr2"         "1.3.0"
ids           "ids"           "1.0.1"
infer         "infer"         "1.1.0"
ini           "ini"           "0.3.1"
ipred         "ipred"         "0.9-15"
IRdisplay     "IRdisplay"     "1.1"
IRkernel      "IRkernel"      "1.3.2"
isoband       "isoband"       "0.3.0"
iterators     "iterators"     "1.0.14"
jquerylib     "jquerylib"     "0.1.4"
jsonlite      "jsonlite"      "2.0.0"
KernSmooth    "KernSmooth"    "2.23-26"
knitr         "knitr"         "1.51"
labeling      "labeling"      "0.4.3"
later         "later"         "1.4.8"
lattice       "lattice"       "0.22-9"
lava          "lava"          "1.9.2"
lbfgs         "lbfgs"         "1.2.1.2"
lifecycle     "lifecycle"     "1.0.5"
listenv       "listenv"       "1.0.0"
lmtest        "lmtest"        "0.9-40"
lpSolve       "lpSolve"       "5.6.23"
lubridate     "lubridate"     "1.9.5"
magrittr      "magrittr"      "2.0.5"
MASS          "MASS"          "7.3-66"
Matrix        "Matrix"        "1.7-5"
memoise       "memoise"       "2.0.1"
methods       "methods"       "4.5.3"
mime          "mime"          "0.13"
miniUI        "miniUI"        "0.1.2"
mixopt        "mixopt"        "0.1.3"
modeldata     "modeldata"     "1.5.1"
modelenv      "modelenv"      "0.2.0"
ModelMetrics  "ModelMetrics"  "1.2.2.2"
modelr        "modelr"        "0.1.11"
munsell       "munsell"       "0.5.1"
nlme          "nlme"          "3.1-170"
nnet          "nnet"          "7.3-20"
numDeriv      "numDeriv"      "2016.8-1.1"
nycflights13  "nycflights13"  "1.0.2"
openssl       "openssl"       "2.4.2"
otel          "otel"          "0.2.0"
pak           "pak"           "0.11.1"
parallel      "parallel"      "4.5.3"
parallelly    "parallelly"    "1.48.0"
parsnip       "parsnip"       "1.6.0"
patchwork     "patchwork"     "1.3.2"
pbdZMQ        "pbdZMQ"        "0.3-14"
pillar        "pillar"        "1.11.1"
pkgbuild      "pkgbuild"      "1.4.8"
pkgcache      "pkgcache"      "2.2.4"
pkgconfig     "pkgconfig"     "2.0.3"
pkgdown       "pkgdown"       "2.2.1"
pkgload       "pkgload"       "1.5.3"
plyr          "plyr"          "1.8.9"
praise        "praise"        "1.0.0"
prettycode    "prettycode"    "1.1.0"
prettyunits   "prettyunits"   "1.2.0"
pROC          "pROC"          "1.19.0.1"
processx      "processx"      "3.9.0"
prodlim       "prodlim"       "2026.03.11"
profvis       "profvis"       "0.4.0"
progress      "progress"      "1.2.3"
progressr     "progressr"     "1.0.0"
promises      "promises"      "1.5.0"
proxy         "proxy"         "0.4-29"
ps            "ps"            "1.9.3"
purrr         "purrr"         "1.2.2"
quadprog      "quadprog"      "1.5-8"
quantmod      "quantmod"      "0.4.29"
R6            "R6"            "2.6.1"
ragg          "ragg"          "1.5.2"
randomForest  "randomForest"  "4.7-1.2"
rappdirs      "rappdirs"      "0.3.4"
rcmdcheck     "rcmdcheck"     "1.4.0"
RColorBrewer  "RColorBrewer"  "1.1-3"
Rcpp          "Rcpp"          "1.1.2"
RcppArmadillo "RcppArmadillo" "15.4.2-1"
RCurl         "RCurl"         "1.98-1.19"
readr         "readr"         "2.2.0"
readxl        "readxl"        "1.5.0"
recipes       "recipes"       "1.3.3"
rematch       "rematch"       "2.0.0"
rematch2      "rematch2"      "2.1.2"
repr          "repr"          "1.1.7"
reprex        "reprex"        "2.1.1"
reshape2      "reshape2"      "1.4.5"
rlang         "rlang"         "1.3.0"
rmarkdown     "rmarkdown"     "2.31"
RODBC         "RODBC"         "1.3-26.1"
roxygen2      "roxygen2"      "8.0.0"
rpart         "rpart"         "4.1.27"
rprojroot     "rprojroot"     "2.1.1"
rsample       "rsample"       "1.3.2"
RSQLite       "RSQLite"       "3.53.3"
rstudioapi    "rstudioapi"    "0.19.0"
rversions     "rversions"     "3.0.0"
rvest         "rvest"         "1.0.5"
S7            "S7"            "0.2.2"
sass          "sass"          "0.4.10"
scales        "scales"        "1.4.0"
selectr       "selectr"       "0.6-0"
sessioninfo   "sessioninfo"   "1.2.4"
sfd           "sfd"           "0.1.0"
shape         "shape"         "1.4.6.1"
shiny         "shiny"         "1.14.0"
slider        "slider"        "0.3.3"
sourcetools   "sourcetools"   "0.1.7-2"
sparsevctrs   "sparsevctrs"   "0.3.6"
splines       "splines"       "4.5.3"
splitfngr     "splitfngr"     "0.1.2"
SQUAREM       "SQUAREM"       "2026.1"
stats         "stats"         "4.5.3"
stats4        "stats4"        "4.5.3"
stringi       "stringi"       "1.8.7"
stringr       "stringr"       "1.6.0"
survival      "survival"      "3.8-9"
sys           "sys"           "3.4.3"
systemfonts   "systemfonts"   "1.3.2"
tailor        "tailor"        "0.1.0"
tcltk         "tcltk"         "4.5.3"
testthat      "testthat"      "3.3.2"
textshaping   "textshaping"   "1.0.5"
tibble        "tibble"        "3.3.1"
tidymodels    "tidymodels"    "1.4.1"
tidyr         "tidyr"         "1.3.2"
tidyselect    "tidyselect"    "1.2.1"
tidyverse     "tidyverse"     "2.0.0"
timechange    "timechange"    "0.4.0"
timeDate      "timeDate"      "4052.112"
tinytex       "tinytex"       "0.60"
tools         "tools"         "4.5.3"
tseries       "tseries"       "0.10-62"
TTR           "TTR"           "0.24.4"
tune          "tune"          "2.1.0"
tzdb          "tzdb"          "0.5.0"
urca          "urca"          "1.3-4"
urlchecker    "urlchecker"    "2.0.0"
usethis       "usethis"       "3.2.1"
utf8          "utf8"          "1.2.6"
utils         "utils"         "4.5.3"
uuid          "uuid"          "1.2-2"
vctrs         "vctrs"         "0.7.3"
viridisLite   "viridisLite"   "0.4.3"
vroom         "vroom"         "1.7.1"
waldo         "waldo"         "0.6.2"
warp          "warp"          "0.2.3"
whisker       "whisker"       "0.4.1"
withr         "withr"         "3.0.3"
workflows     "workflows"     "1.3.0"
workflowsets  "workflowsets"  "1.1.1"
xfun          "xfun"          "0.60"
xml2          "xml2"          "1.6.0"
xopen         "xopen"         "1.0.1"
xtable        "xtable"        "1.8-8"
xts           "xts"           "0.14.2"
yaml          "yaml"          "2.3.12"
yardstick     "yardstick"     "1.4.0"
zip           "zip"           "3.0.1"
zoo           "zoo"           "1.8-15"
>
```

## Julia Packages

`julia -E 'using InteractiveUtils; versioninfo()'`:

```text
Julia Version 1.12.6
Commit 15346901f00 (2026-04-09 19:20 UTC)
Build Info:
  Official https://julialang.org release
Platform Info:
  OS: Linux (x86_64-linux-gnu)
  CPU: 4 × AMD EPYC 7763 64-Core Processor
  WORD_SIZE: 64
  LLVM: libLLVM-18.1.7 (ORCJIT, znver3)
  GC: Built with stock GC
Threads: 1 default, 1 interactive, 1 GC (on 4 virtual cores)
Environment:
  JULIA_DEPOT_PATH = /opt/julia
  JULIA_PKGDIR = /opt/julia
nothing
```

`julia -E 'import Pkg; Pkg.status()'`:

```text
Status `/opt/julia/environments/v1.12/Project.toml`
  [f67ccb44] HDF5 v0.17.3
  [7073ff75] IJulia v1.34.4
  [c3e4b0f8] Pluto v1.0.3
nothing
```
