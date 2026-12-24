# readme.md

This is STB's `README.md` file. It covers what STB is, what each file does, and other helpful details.

## FAQ

**1. Q: Where can I see STB's EULA and third-party licenses? (for legal reasons)**  
**A:** The EULA is located in the `LICENSE` file in the project root, and the third-party licenses are in `THIRD_PARTY_LICENSES` (also in the project root).

**2. Q: What does each file do?**

**A:**
in project root:
1. ``LICENSE``: Is STBS EULA.
2. ``THIRD_PARTY_LICENSES``: Holds the License for **Tianocore EDK II**.
3. ``readme.md``: Is the file your reading right now.

in folders:
in .github/workflows/:

``build.yml``: Handles building STB and creating the file you install.

in STBPkg:
``STBPkg.dec``: Handles defining STB so ``build.yml`` knows what its building.

``STBPkg.dsc``: Describes how to compile STB for ``build.yml``.

``STBPkg.fdf``: Defines the memory layout.

in Application/Main:

``Main.c``: Entry point for STBs control app

``Main.inf``: Defines the source files, libraries, dependencies, and entry point so ``build.yml`` can build STB.


