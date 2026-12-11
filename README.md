Πρώτο μέλος :
Βασίλης Καφρίτσας
1115202100060
sdi2100060@di.uoa.gr
2ο έτος

Δεύτερο μέλος :
Ιουλία Οσανττσίβ
1115202100130
sdi2100130@di.uoa.gr
2ο έτος

<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<h3 align="center">Werewolves VS Vampires</h3>

  <p align="center">
    A C++ grid-based simulation and interactive game including Vampires against Werewolves on a procedurally generated terrain with a player-controlled observer avatar.
    <br />
    <a href="https://github.com/VasilisKafritsas/CPP-Project"><strong>Explore the code »</strong></a>
    <br />
    <br />
    <a href="https://github.com/VasilisKafritsas/CPP-Project/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/VasilisKafritsas/CPP-Project/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#key-features">Key Features</a></li>
        <li><a href="#project-structure">Project Structure</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation & Compilation</a></li>
      </ul>
    </li>
    <li><a href="#gameplay--usage">Gameplay & Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

`Werewolves VS Vampires` is a C++ Object-Oriented Programming project based on the spring 2022 *Object-Oriented Programming* assignment. It models a dynamic 2D world of dimensions `(x, y)` populated by **Vampire** and **Werewolf** factions alongside a **player avatar** who supports one faction without attacking or being attacked.

### Key Features

* **Shared Entity Hierarchy:** Vampires, Werewolves, and the player avatar derive from a common base entity type and move across a bounded `(x, y)` grid where each cell holds at most one entity at a time.
* **Procedural Terrain & Obstacles:** Generates a map composed mainly of passable ground along with random **water** and **tree** obstacles that block movement.
* **Faction-Specific Movement & AI:**
  * Initial population per faction scales up to `x * y / 15` (with equal counts of Vampires and Werewolves).
  * Entities randomly move or wait each turn; Werewolves move orthogonally (up, down, left, right) by one tile, while Vampires can also move diagonally by one tile.
* **Proximity Combat & Ally Healing:**
  * Adjacent allies may randomly transfer healing (increasing health by 1 and decreasing healing charges by 1, initialized randomly in `[0-2]`) when an ally is not at full health.
  * Adjacent rival entities decide whether to attack or retreat based on power levels (initialized in `[1-3]`, defense in `[1-2]`), with damage calculated from attacker power and defender defense.
  * Entities reaching `0` health are removed from the map and the game ends with a win message when a faction's population reaches zero.
* **Day/Night Cycle & Magic Healing Potions:**
  * Day and night alternate over gameplay.
  * The player starts with `1` magic healing potion and can pick up additional potions placed on the map (`+1` potion).
  * The player can heal all members of their supported faction when holding potions during the faction's active window (**day** for Vampires, **night** for Werewolves).
* **Interactive Controls, Pause & Status View:** Move the avatar with keyboard input, pause simulation flow to inspect live stats (active Vampires, active Werewolves, and held magic potions), or quit at any time.

### Project Structure

* `Makefile` — Build configuration for compiling the project.
* `lib.h` — Shared headers/definitions.
* `classes.h` / `classes.cpp` — Class declarations and implementations for game entities and world objects.
* `functions.h` / `functions.cpp` — Core simulation, map generation, movement, combat, and game-loop logic.
* `main.cpp` — Program entry point and user interaction flow.

### Built With

* ![C++][C++-badge]
* ![Make][Make-badge]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

Follow these steps to build and run the project locally.

### Prerequisites

* A C++ compiler supporting your codebase standard (e.g., `g++` or `clang++`)
* `make` (if building via the provided `Makefile`)

### Installation & Compilation

1. Clone the repository
   ```sh
   git clone [https://github.com/VasilisKafritsas/CPP-Project.git](https://github.com/VasilisKafritsas/CPP-Project.git)

2. Navigate to the project directory
   ```sh
   cd CPP-Project
   ```
3. Compile using `make`
   ```sh
   make
   ```
   *(Alternatively, compile directly with your C++ compiler if needed, e.g., `g++ -std=c++17 main.cpp classes.cpp functions.cpp -o wnv_game`.)*

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Gameplay & Usage

1. Run the compiled binary from your terminal:
   ```sh
   ./main
   ```
2. Enter the desired map dimensions `(x, y)` at startup and choose whether to support **Vampires** or **Werewolves**.
3. Use keyboard controls to move your avatar (`V` or `W` marker depending on supported faction) across passable terrain, collect magic healing potions, and trigger faction-wide healing during the matching day/night phase.
4. Use the pause/quit options during play to inspect active Vampire/Werewolf counts and potion inventory, or end the session.

*(Update this section with the exact keybindings and binary name implemented in `main.cpp` and `Makefile`.)*

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [ ] Add configurable simulation speed and step-by-step turn logging
- [ ] Expand unit/integration tests for combat damage, healing bounds, and boundary checks
- [ ] Add optional save/replay or richer terminal/UI rendering

See the [open issues](https://github.com/VasilisKafritsas/CPP-Project/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](https://github.com/VasilisKafritsas/CPP-Project/issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the `[project_license]` License. See `LICENSE.txt` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Vasilis Kafritsas - [@VasilisKafritsas](https://github.com/VasilisKafritsas) - vasiliskafri@gmail.com

Project Link: [https://github.com/VasilisKafritsas/CPP-Project](https://github.com/VasilisKafritsas/CPP-Project)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* Spring 2022 *Object-Oriented Programming* course specification (`WnV_the_game`)
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) for the README structure

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/VasilisKafritsas/CPP-Project.svg?style=for-the-badge
[contributors-url]: https://github.com/VasilisKafritsas/CPP-Project/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/VasilisKafritsas/CPP-Project.svg?style=for-the-badge
[forks-url]: https://github.com/VasilisKafritsas/CPP-Project/network/members
[stars-shield]: https://img.shields.io/github/stars/VasilisKafritsas/CPP-Project.svg?style=for-the-badge
[stars-url]: https://github.com/VasilisKafritsas/CPP-Project/stargazers
[issues-shield]: https://img.shields.io/github/issues/VasilisKafritsas/CPP-Project.svg?style=for-the-badge
[issues-url]: https://github.com/VasilisKafritsas/CPP-Project/issues
[license-shield]: https://img.shields.io/github/license/VasilisKafritsas/CPP-Project.svg?style=for-the-badge
[license-url]: https://github.com/VasilisKafritsas/CPP-Project/blob/master/LICENSE.txt
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/linkedin_username
[C++-badge]: https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white
[Make-badge]: https://img.shields.io/badge/GNU%20Make-427819?style=for-the-badge&logo=gnu&logoColor=white
