<!-- META products: [CE] -->


### Prerequisites

Before proceeding with building DBeaver, ensure that your system meets the following prerequisites:

* **JDK 21 or higher**: DBeaver currently uses [OpenJDK 21](https://adoptium.net/) as the default Java Development Kit.
   Make sure you have JDK 21 or a newer version installed.

> **Important**: OpenJDK is an open-source version of Java. This means you do not need to purchase a separate Java
license to use DBeaver.

* **Apache Maven 3.9.0 or higher**: This is required for managing the project's build. You can download it from
   the [Apache Maven website](https://maven.apache.org/).
* **Git**: Needed for cloning the DBeaver repository. If you do not have Git installed, visit
   the [official Git website](https://git-scm.com/) for download and installation instructions.
* **Internet Access**: Required for downloading dependencies and other necessary components during the build process.

### Build steps

1. Clone the DBeaver repository:
   ```sh
   git clone https://github.com/dbeaver/dbeaver.git dbeaver
   cd dbeaver
   ```
2. To build the project, use the appropriate script for your operating system:

    On Windows, run:
      ```sh
      cd tools
      build.cmd
      ```
    On Linux or macOS, run:
      ```sh
      cd tools
      ./build.sh
      ```

After the build process completes, the binaries can be found in the `product/community/target/products` directory.
