# Repository Structure

Verified against the uploaded official `__init__.py` files, `blender_manifest.toml` (version 1.0.3, `blender_version_min = "4.5.0"`), and the relative imports in every module. Static checks only: Blender has not been run.

## Layout

```
blender_manifest.toml      extension manifest; read by utils/constants.py (ADDON_VERSION)
__init__.py                root package: register()/unregister() for each subpackage
utils/
  __init__.py              re-exports constants, model_spec, pose, shapekeys
  constants.py             ADDON_ROOT, ADDON_VERSION, SHAPEKEY_VALUE_RANGE
  model_spec.py            per-model registry (MODELS), joint names, texture items
  pose.py                  rodrigues <-> quaternion helpers
  shapekeys.py             shape key slider range fix
operators/
  __init__.py              registers model, shape, pose, animation, export
  model.py                 add body model mesh
  shape.py                 shape operators
  pose.py                  pose operators (incl. hand pose, poseshapes)
  animation.py             animation import (.npz)
  export.py                FBX / Alembic export
panels/
  __init__.py
  viewport.py              SMPL Models sidebar panel
properties/
  __init__.py
  smplx_properties.py      PG_SMPLXProperties (stored on WindowManager)
preferences/
  __init__.py              registers preferences classes
  preferences.py           SMPLX_AP_Preferences (add-on preferences panel)
handlers/
  __init__.py
  selection.py             msgbus / load_post sync of panel to active body mesh
```

Imports are relative (`from ..utils.model_spec import ...`), so `utils/`, `operators/`, `panels/`, `properties/`, `preferences/` and `handlers/` must sit directly under the package root.

## Runtime data (not in this repository)

The code reads these from `data/` at the package root. The `data/` folder is excluded from git (see `.gitignore`) because it holds SMPL-X / SMPL+H model data under the SMPL-X Model License (`LICENSE.md`):

- Body model `.blend` files named in `utils/model_spec.py` (`blend_files`, e.g. `smplh_model_20260511.blend`), loaded from `data/<file>` by `operators/model.py`
- `data/smplx_uv_2023.npz` (UV layout), `operators/model.py`
- `data/smplx_handposes.npz` (hand poses), `operators/pose.py`, `operators/animation.py`
- Shape regressors `data/smplx_measurements_to_betas_{male,female}.json` (or similar), `operators/shape.py`
- Textures named in `utils/model_spec.py` (`smplx_texture_*.png`, `smplx_texture_rainbow.png`), loaded from `data/` by `operators/model.py`

## Not verified / outstanding

- `smplx_uv_2023.npz` is currently tracked at the repository root on `main`. The code expects it at `data/smplx_uv_2023.npz`, and it is licensed model data. This branch does not move, add, or delete it.
- The official sources for the `handlers/` and `preferences/` folder names were inferred from the root `__init__.py` and from relative imports; they match the uploaded files.
- No runtime testing in Blender has been performed.
