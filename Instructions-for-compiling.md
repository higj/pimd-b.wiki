## Ubuntu (Method #1)

1. Install **GCC 13** using:

    ```console
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get install g++-13
    sudo apt-get install gcc-13
    ```

2. Download and unzip **Open MPI** (version 5.0) tarball:

    ```console
    wget https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.gz
    gunzip -c openmpi-5.0.3.tar.gz | tar xf -
    ```

3. Install **Open MPI**:

    ```console
    cd openmpi-5.0.3
    ./configure --prefix="/home/<user>/.openmpi"
    sudo make all install
    ```

    (*Note*: In this example, Open MPI is installed into `/home/<user>/.openmpi`, where the Ubuntu user folder name should be substituted instead of `<user>`. You can choose a different directory. Consult the official [FAQ](https://www.open-mpi.org/faq/?category=building) for more information.)

4. Clone the repository to a folder of your choosing (here referred to as `<folder>`).

5. Configure **CMake**:
    ```console
    cmake -B <folder>/build -DCMAKE_BUILD_TYPE=Release -DNDIM=3 -DFACTORIAL_BOSONIC_ALGORITHM=0 -DCMAKE_CXX_COMPILER=g++-13 -DCMAKE_C_COMPILER=gcc-13 -DMPI_HOME=/home/<user>/.openmpi
    ```
6. Build the project:
    ```console
    cmake --build <folder>/build --config Release
    ```

## Ubuntu (Method #2)

(*Courtesy of Roy Podgaetsky*)

1. Install GCC 13, if necessary (Ubuntu 24.04 ships with it, by default).

2. Download and unzip **Open MPI** (version 4.1.4) tarball:

   ```console
   wget https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.4.tar.gz
   tar -xvf openmpi-4.1.4.tar.gz
   ```

3. Configure and compile Open MPI:
    ```console
    cd openmpi-4.1.4
    mkdir build; cd build
    ../configure --prefix $PATH_TO_DIR$/openmpi-4.1.4/bin
    make -j 8 all; make -j 8 install
    ```

4. Go to PIMD build directory (following the instructions in the [README](https://github.com/higj/pimd-b/blob/master/README.md)) and run:
    ```console
    cmake -DCMAKE_BUILD_TYPE=Release -DNDIM=1 -DCMAKE_PREFIX_PATH=$PATH_TO_DIR$/openmpi-4.1.4/bin/mpiexec -DCMAKE_C_COMPILER=$PATH_TO_DIR$/openmpi-4.1.4/bin/mpicc -DCMAKE_CXX_COMPILER=$PATH_TO_DIR$/openmpi-4.1.4/bin/mpicxx ..
    cmake --build .
	```