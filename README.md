# Tripod Stand

A wireframe tripod stand for displaying small objects like air plants.

I saw a welded wire version of this stand for sale, but I wanted something that I could easily adjust to different sizes and shapes of plant. The model is parametric, and the size, angles, and wire width can all be adjusted independently.

![](images/with_plant.jpg)
![](images/big_and_small.jpg)

## Printing

This model is designed to be printed on a standard consumer grade FDM printer using any standard filament such as PLA.

While this model doesn't have any true overhangs, supports are required to stabilize the print or it will detach from
the print bed. For the cleanest results, use snug supports and paint the supports on only the bottom of the legs.

![](images/supports.png)

## Dimensions

This design is parametric. The included export script will export the stand in 50mm, 65mm, and 80mm sizes by default.
The size indicates the approximate width of the legs. The size can be adjusted in the export script, or by updating
`default_width` in `tripod stand.scad`.

## Models in this Project

|Image|Name|File|Description|
|-|-|-|-|
|![](images/model.png)|`tripod_stand`|`tripod stand.scad`|The tripod stand.|

## More Projects

If you're interested in more of my projects, you can find them on my website, [Mostly Useful Stuff](https://mostlyusefulstuff.com).

# Project Setup for Local Editing

Everything below this point is only relevant if you want to download this project and make edits.

## Cloning this Repository

This project uses a submodule for common SCAD code. If the submodule is not initialized, the `openscad-utilities`
directory will be empty, and the project won't render.

To get the submodule code when cloning, add the `--recurse-submodules` option to the clone command. For example:
> `git clone [Project URL] --recurse-submodules`

If you've already cloned the project, run this command in the project root to pull down the submodule:
> `git submodule update --init`

## Exporting Model Files

There are two options for exporting the models:

1. Through the provided [SCAD Export](https://github.com/CharlesLenk/scad_export) script.
2. Manually through the [OpenSCAD](https://openscad.org/) UI.

As of 2024, the OpenSCAD development preview uses a new rendering engine called Manifold. Using the development preview
with Manifold will render the models many times faster, regardless of how you export this project.

### 1. Exporting with the Script

The `export.py` script depends on SCAD Export. To set up SCAD Export and run the script, follow the
[SCAD Export quick start guide](https://github.com/CharlesLenk/scad-export/wiki/1.-Usage#quick-start).

### 2. Exporting Manually

1. Open `export map.scad` in OpenSCAD. This is the file that's used by the export script, and has a reference to the models in the project. For more advanced control over the model, or if no `export map.scad` exists in the project, the project `.scad` files can be used instead.
2. Set `name` at the top of `export map.scad` to the model to export, for example `name = "example_model";`. The available names
are listed in the `if/else` block in the same file.
3. If the file has other variables at the top, such as a size, set those to the values you want.
4. Using OpenSCAD's menu options, render the model, then export it.
