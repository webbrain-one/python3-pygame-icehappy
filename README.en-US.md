

[![MIT License](https://img.shields.io/apm/l/atomic-design-ui.svg?)](https://github.com/tterb/atomic-design-ui/blob/master/LICENSEs)
![Python Version](https://img.shields.io/github/pipenv/locked/python-version/metabolize/rq-dashboard-on-heroku)

## Project Name
Project Name: python3-pygame-icehappy

A desktop match-3 puzzle game developed using Python3 and Pygame. This project adopts a modular file-based architecture, independently designing and implementing algorithms for matching, swapping, and dead-end board detection. I also handled the UI design, implementing core features of "Happy Match" such as level selection, coins, move limits, matching, and random block distribution.

## Project Introduction

Happy Match is a widely recognized game. The core gameplay involves loading various animal characters, which players can swap. Similar to other match-3 mechanics, when three or more animals align in a straight line or T-shape, they are eliminated and replaced with new ones. Clearing a specific number of animals or achieving certain objectives (e.g., breaking ice blocks) counts as passing the level.

This project is a desktop match-3 game developed with Python3 and Pygame. Using a modular file structure, it independently implements algorithms for matching, swapping, and dead-end detection. I also handled the UI design, gathering online resources and creating custom assets to simulate and implement core features of Happy Match, including level selection, coins, moves, matching, and random block distribution, highly replicating the mobile version's experience.

### File Structure

The file organization is somewhat unstructured, as I haven't refactored it since completion. The layout is relatively straightforward: `main.py` serves as the project entry point, handling package imports, mouse/keyboard event listening, global BGM playback, and level selection UI rendering. `manage.py` implements all the core logic. The relationships between classes and functions are briefly outlined below:

| Class/Function Name | Brief Description |
| ----- | -------------------- |
| SoundPlay | Audio playback class, referencing various BGMs from the Sound folder |
| Tree | Level selection tree class, defining the positions where level nodes appear |
| ManagerTree | Tree management class, used for tree rendering, text loading, mouse event handling, etc. |
| Element | Base element class representing animals, ice blocks, selection cursors, etc. Used for object instantiation and declares the `move` method |
| Board | Information panel showing remaining moves, next level, etc., displayed during or after level completion |
| Manager | The primary logic handling class, including functions for coordinate conversion, element resetting, level rendering, etc. Mouse event handling and post-swap validation logic are also implemented here. Refer to the code and comments for specific implementation details |

## How to Run

After installing the Python3 environment and the Pygame library, simply run `main.py`.

## Project Features

1. Extensive original soundtrack and image assets;
2. Integration of the Pygame module;
3. Modular file structure, using arrays to render animal characters, with a custom cursor replacing the default mouse pointer;
4. Basic swap-and-match mechanics and dead-end board detection algorithm;
5. Polished and highly faithful audio playback and image loading;
6. Complete level selection, scoring, and stamina/coin system.

## Potential Issues

1. Bug: The dead-end detection algorithm may fail in certain edge cases;
2. Animal placement is entirely random, making level difficulty unquantifiable;
3. Performance may be suboptimal on some high-resolution displays.

## Notes

Recently, I noticed many people using this project for paid downloads or tutorials. Embracing open-source principles, I do not object to code sharing, but please cite the source and comply with the [MIT](http://www.opensource.org/licenses/mit-license.php) license.

## Screenshots:

![Level Selection](https://springboot-blog-1256194683.cos.ap-beijing.myqcloud.com/pic/py-1.jpg)

![In-Game](https://springboot-blog-1256194683.cos.ap-beijing.myqcloud.com/pic/py-2.jpg)
