## Setup
```
mkdir trilinos
cd trilinos
git clone git@github.com:cwsmith/Trilinos.git src
cd  src
git clone git@github.com:SCOREC/core.git SCOREC
```
## Build and Test
```
mkdir build
cd build
../config-zoltan2-parma.sh # see below
make -j32
ctest
```
## Configure Script
```
#!/bin/bash -ex
TRILINSTALLDIR=../install
TRILSRCDIR=../src
MPIDIR=/path/to/mpi/install/dir
PARMETISDIR=/path/to/parmetis/install/dir/with/64b/index/type

cmake \
-D CMAKE_BUILD_TYPE:STRING="DEBUG" \
-D CMAKE_INSTALL_PREFIX:PATH=$TRILINSTALLDIR \
-D CMAKE_VERBOSE_MAKEFILE:BOOL=OFF \
-D BUILD_SHARED_LIBS:BOOL=ON \
-D Trilinos_EXTRA_LINK_FLAGS:STRING="-ldl" \
\
-D TPL_ENABLE_MPI:BOOL=ON \
-D MPI_BASE_DIR:PATH=$MPIDIR \
-D MPI_EXEC_MAX_NUMPROCS:STRING=16 \
\
-D TPL_ENABLE_BinUtils:BOOL=OFF \
-D TPL_ENABLE_Pthread:BOOL=OFF \
\
-D CMAKE_C_FLAGS:STRING="-g -Wall -Wclobbered  -Wempty-body  -Wignored-qualifiers -Wmissing-field-initializers  -Wmissing-parameter-type -Wold-style-declaration -Woverride-init  -Wsign-compare  -Wtype-limits   -Wuninitialized -Winit-self -fstrict-aliasing " \
-D CMAKE_CXX_FLAGS:STRING="-g -Wall -Wclobbered  -Wempty-body  -Wignored-qualifiers -Wmissing-field-initializers  -Wsign-compare  -Wtype-limits   -Wuninitialized -Winit-self -fstrict-aliasing " \
-D CMAKE_Fortran_FLAGS:STRING="-g " \
\
-D Trilinos_ENABLE_EXPLICIT_INSTANTIATION:BOOL=ON \
-D Trilinos_ENABLE_ALL_OPTIONAL_PACKAGES:BOOL=OFF \
-D Trilinos_ENABLE_TESTS:BOOL=OFF \
-D Trilinos_ENABLE_EXAMPLES:BOOL=OFF \
-D Trilinos_VERBOSE_CONFIGURE:BOOL=OFF \ 
\
-D Trilinos_ENABLE_Zoltan2:BOOL=ON \
-D Zoltan2_ENABLE_EXAMPLES:BOOL=ON \
-D Zoltan2_ENABLE_TESTS:BOOL=ON \
-D Zoltan2_ENABLE_Experimental:BOOL=ON \
\
-D Trilinos_ENABLE_SCOREC:BOOL=ON \
-D PCU_COMPRESS:BOOL=ON \
-D ENABLE_ZOLTAN:BOOL=OFF \ 
-D SCOREC_DISABLE_STRONG_WARNINGS:BOOL=ON \
-D Trilinos_ENABLE_EXPORT_MAKEFILES:BOOL=OFF \
-D Trilinos_ASSERT_MISSING_PACKAGES:BOOL=OFF \
\
-D TPL_ENABLE_ParMETIS:STRING=ON \
-D ParMETIS_INCLUDE_DIRS:PATH="$PARMETISDIR/include" \
-D ParMETIS_LIBRARY_DIRS:PATH="$PARMETISDIR/lib" \
-D TPL_ENABLE_METIS:STRING=ON \
-D METIS_INCLUDE_DIRS:PATH="$PARMETISDIR/include" \
-D METIS_LIBRARY_DIRS:PATH="$PARMETISDIR/lib" \
\
-D Teuchos_ENABLE_STACKTRACE=OFF \
$TRILSRCDIR
```