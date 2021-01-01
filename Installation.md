# ChromeOS
Make sure Linux is installed on your device. You can follow these [installation instructions](https://support.google.com/chromebook/answer/9145439?hl=en)

1. Install the necessary packages for LLVM's automatic installation script.

    `sudo apt install lsb-release wget software-properties-common`

1. Install LLVM

    `sudo bash -c "$(wget -O - https://apt.llvm.org/llvm.sh)"`

1. Install other necessary packages

    `sudo apt install clang clang-tidy clang-format libx11-dev`

1. Use the newest version of `clang++`

    `sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/lib/llvm-11/bin/clang++ 100`