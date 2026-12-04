# Modern ISOBMFF Library

mmtisobmff is an ISOBMFF reader and writer library with MPEG-H 3D Audio support.

For documentation and usage, please have a look at the [Wiki](https://github.com/Fraunhofer-IIS/mmtisobmff/wiki/home).

## Supported architectures

mmtisobmff is built and tested using the following architectures and toolchains:

<table>
  <tr>
    <th align="center" valign="center"><strong></strong></th>
    <th align="center" valign="center"><strong></strong>Architecture</th>
    <th align="center" valign="center"><strong></strong>Toolchain</th>
  </tr>
  <tr>
    <td><strong>Windows</strong></td>
    <td>
        x86<br />
        x86_64
    </td>
    <td>
        VS2019<br />
        VS2017
    </td>
  </tr>
  <tr>
    <td><strong>macOS</strong></td>
    <td>
        x86_64<br />
        arm64
    </td>
    <td>
        apple-clang 12.0.5 (Intel)<br />
        apple-clang 13.1.6 (ARM)
    </td>
  </tr>
  <tr>
    <td><strong>Linux</br>(Ubuntu 22.04)</strong></td>
    <td>
        x86<br />
        x86_64<br />
        RISC-V
    </td>
    <td>
        clang 14.0.0
    </td>
  </tr>
  <tr>
    <td><strong>Linux</br>(Debian 11)</strong></td>
    <td>
        x86<br />
        x86_64<br />
        arm32v7<br />
        arm64
    </td>
    <td>
        clang 11.0.1<br />
        gcc 10.2.1
    </td>
  </tr>
  <tr>
    <td><strong>Android</strong></td>
    <td>
        x86<br />
        x86_64<br />
        arm32v7<br />
        arm64
    </td>
    <td>
        clang 14.0.0
    </td>
  </tr>
  <tr>
    <td><strong>iOS</strong></td>
    <td>
        x86_64<br />
        arm64
    </td>
    <td>
        apple-clang 12.0.5
    </td>
  </tr>
</table>

Support for further platforms and architectures can be requested directly from [Fraunhofer IIS](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html).

## Build

mmtisobmff uses [CMake](https://cmake.org/) (version >= 3.16) to configure and build the project. A working CMake installation is therefore required to build the software.

The following project-specific CMake parameters are available:

<table>
<tr>
<td><code>mmtisobmff_BUILD_BINARIES</code></td>
<td>Enable / Disable demo tool compilation.</td>
</tr>
<tr>
<td><code>mmtisobmff_BUILD_DOC</code></td>
<td>
Enable / Disable documentation generation (requires a working [Doxygen](https://www.doxygen.nl/) installation).
</td>
</tr>
<tr>
<td><code>USE_PKGCONFIG_DEPS</code></td>
<td>Consume the dependencies via pkg-config from a system-wide installation instead of downloading and building them locally.</td>
</tr>
</table>

### How to build using CMake

Find below the basic instructions to build the project or visit the ["Wiki Build"](https://github.com/Fraunhofer-IIS/mmtisobmff/wiki/Build-instructions) page(s) to get further information (additional build parameters and platform specific build instructions).

1. Clone the project and make a build folder.
   ```
   $ git clone https://github.com/Fraunhofer-IIS/mmtisobmff.git
   $ mkdir -p build
   ```
2. Configure the project using CMake.
   ```
   $ cmake -S mmtisobmff -B build -DCMAKE_BUILD_TYPE=Release
   ```
3. Build the project.
   ```
   $ cmake --build build --config Release
   ```

## Contributing

Contributions may be done through a pull request to the upstream repository.

- Create a fork based on the latest master branch.
- Apply changes to the fork.
- You may add the author names to [AUTHORS.md](./AUTHORS.md) if the changes are significant.
- Accept the CLA.
- Create a pull request to the upstream repository. The request must contain a detailed description of its purpose.

## Links

- [www.mpegh.com](https://mpegh.com/)
- [Fraunhofer IIS MPEG-H Audio](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html)

## License

Please see the [LICENSE.txt](./LICENSE.txt) file for the terms of use that apply to the software in this repository.

Fraunhofer supports the development of MPEG-H products and services by offering additional software, documentation, and technical advice. In addition, it operates the MPEG-H Trademark Program to ease interoperability testing of end-products. Please visit [www.mpegh.com](https://mpegh.com) for more information.

For more information, please contact amm-info@iis.fraunhofer.de
