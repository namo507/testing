# Platformer 4.0 · A browser game and its classroom lessons

Why do the hills move faster than the mountains? In the Hills level, three background layers respond to just two settings. Reading those settings alongside the code that draws each frame gives a short introduction to parallax, shared state and object-oriented JavaScript.

This is a study fork of the [Winter 2025 student edition](https://github.com/Parallaxes/platformer4x-LEAAAAM), built on Nighthawk Coding’s Jekyll site. The project combines a browser platformer, lesson notebooks and a separate Socket.IO service.

[Parallax lesson](_posts/2024-03-29-Backgrounds_parallax.md) · [Level design notes](_posts/2023-11-27-Game_levels.md) · [JavaScript modules](assets/js/platformer/)

## Follow a single frame

```mermaid
flowchart TD
    A["Jekyll renders the page and module paths"] --> B["GameSetup registers level definitions"]
    B --> C["GameLevel loads images and creates canvases"]
    C --> D["GameEnv updates, serializes and draws objects"]
    D --> E{"Level complete with another level available?"}
    E -->|No| F["Request the next frame"]
    F --> D
    E -->|Yes| G["Destroy old objects and switch levels"]
    G --> C
```

The [entry page](index.md) calls [GameSetup](assets/js/platformer/GameSetup.js) to assemble the levels and [GameControl](assets/js/platformer/GameControl.js) to start the loop. [GameLevel](assets/js/platformer/GameLevel.js) loads each object’s image and creates a canvas for it. During play, [GameEnv](assets/js/platformer/GameEnv.js) calls each active object’s update, serialization and drawing methods. The controller pauses those updates during a level transition.

### A small experiment in depth

Read the [Hills configuration](assets/js/platformer/GameSetterHills.js) beside [BackgroundParallax](assets/js/platformer/BackgroundParallax.js). Look for `parallaxSpeed` and `moveOnKeyAction`.

| Layer | Speed setting | Behavior |
| --- | ---: | --- |
| Mountains | 0.1 | Multiplies speed by the shared background direction. |
| Hills | 0.4 | Uses the same direction, with four times the speed setting. |
| Clouds | 0.5 | Keeps moving independently of the direction setting. |

When the direction becomes zero, the first two layers stop scrolling and the clouds continue. The [base background class](assets/js/platformer/Background.js) handles the shared drawing behavior.

## Preview the site

Use Ruby with Bundler and a JavaScript runtime. From the repository root, serve the site with Jekyll so the module paths in the page resolve correctly.

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1 --port 4100
```

Open `http://127.0.0.1:4100/platformer4x/`. The path comes from [the site configuration](_config.yml). The client loads external dependencies and its [multiplayer module](assets/js/platformer/Multiplayer.js) points to a hosted endpoint, so a local preview may still make network requests.

The [Node server](node_backend/index.js) runs separately on port 3000. It assigns connection IDs, relays updates and announces disconnections. Running that server alone leaves the client pointed at the hosted endpoint. The level loader also has some state listeners commented out. See the [backend notes](node_backend/README.md) for deployment context.

## How lessons reach the site

The [notebooks](_notebooks/) become Markdown posts through the [conversion script](scripts/convert_notebooks.py). With Python 3 and the [Python dependencies](requirements.txt) installed, `make convert` generates posts locally. The [Makefile](Makefile) also combines conversion and preview in its default target.

For a dated lesson, use `YYYY-MM-DD-title.ipynb` in `_notebooks/` or `YYYY-MM-DD-title.md` in [`_posts/`](_posts/). Front matter controls categories and search visibility. [Layouts](_layouts/), [shared includes](_includes/) and [Sass styles](_sass/) determine how the pages look. The [Pages workflow](.github/workflows/jekyll-gh-pages.yml) converts notebooks before building the static site. A deployment needs Pages configured for GitHub Actions and a base path matching the target site.

## Credits

See the [upstream student project](https://github.com/Parallaxes/platformer4x-LEAAAAM), [Nighthawk Coding’s teaching site](https://nighthawkcoders.github.io/teacher/), [Apache 2.0 license](LICENSE) and [attribution notice](NOTICE.txt) for the project’s origins and the fastpages lineage of the site templates.
