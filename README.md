# Unreal Funbox 🎮

A playground for building fun little test levels in **Unreal Engine 5**, filled with models made in **[Tripo](https://www.tripo3d.ai/)**.

No pressure, no "real game" yet. Just a sandbox to try ideas, drop in models, and run around.

---

## What's in here

| Thing | What it's for |
|---|---|
| `README.md` | This page. Start here. |
| `docs/tripo-to-unreal.md` | Step-by-step: get a Tripo model into your level. |
| `docs/tripo-character-as-player.md` | Make a rigged Tripo character the player you control (UE 5.8). |
| `SourceModels/Tripo/` | Where you keep the original files you download from Tripo. |
| `.gitignore` | Tells Git to skip the huge temporary folders Unreal makes. |
| `.gitattributes` | Tells Git to store big files (models, textures, levels) with **Git LFS**. |

Your Unreal project files (the `.uproject` file and the `Content/` folder) will live here too once you create the project (step 2 below).

---

## First-time setup (about 20 minutes, once)

### 1. Install the tools

- **Unreal Engine 5** from the [Epic Games Launcher](https://www.unrealengine.com/download).
- **Git** from [git-scm.com](https://git-scm.com/downloads). (Or [GitHub Desktop](https://desktop.github.com/), which is friendlier and includes Git.)
- **Git LFS** from [git-lfs.com](https://git-lfs.com/). Then open a terminal and run this once:

  ```
  git lfs install
  ```

> **Why Git LFS?** Unreal files and 3D models are big. Normal Git chokes on big files, and GitHub rejects any single file over 100 MB. LFS stores them separately so everything stays fast. Free GitHub accounts get a limited amount of LFS storage, so it's best not to commit huge test files you don't need.

### 2. Get this repo onto your computer

With GitHub Desktop: **File → Clone repository → Unreal-Funbox**.

Or in a terminal:

```
git clone https://github.com/drizzyaftermath/Unreal-Funbox.git
```

### 3. Create the Unreal project inside the repo folder

1. Open the Epic Games Launcher and start Unreal Engine 5.
2. Pick **Games → Third Person** (you get a running, jumping character for free).
3. Choose **Blueprint** (not C++). No coding needed.
4. For **Project Location**, choose the `Unreal-Funbox` folder you just cloned.
5. Name the project **Funbox** and click **Create**.

You should now have `Unreal-Funbox/Funbox/Funbox.uproject`.

### 4. Save your first checkpoint

Close Unreal, then in GitHub Desktop write a message like "Create Funbox project" and click **Commit**, then **Push**.
That's it, your project is backed up on GitHub. 🎉

---

## Everyday loop

1. Make a model in Tripo → download it → put it in `SourceModels/Tripo/<model_name>/`.
2. Import it into Unreal (see **[docs/tripo-to-unreal.md](docs/tripo-to-unreal.md)**).
3. Drop it into a level, press **Play**, run around, laugh.
4. Commit and push when something works. Small, frequent commits = easy undo.

## Folder habits inside Unreal

Inside the Unreal **Content Browser**, keep things tidy like this:

```
Content/
  Funbox/
    Maps/        <- your test levels (TestLevel_Bouncy, TestLevel_Night, ...)
    Models/      <- imported Tripo models, one folder each
    Materials/
```

## Ideas for fun test levels

- **Giant & tiny**: import one model, scale copies from 0.1x to 20x, and climb on the big ones.
- **Physics pile**: tick *Simulate Physics* on a bunch of models and knock them over.
- **Night light show**: make the level dark and put colored point lights around your models.
- **Obstacle course**: use models as platforms and see if the character can reach the end.
