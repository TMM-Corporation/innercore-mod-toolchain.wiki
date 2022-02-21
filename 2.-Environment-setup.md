1. Use [this template repo](https://github.com/TMM-Corporation/Mod-Template) or download and unzip into `/toolchain-mod/mods/`
2. Configure make.json from root folder of mod
3. Configure projects.json of the toolchain for selecting the project

The `make.json` file should look like this:

```json
{
  "current": "project-name",
  "projects": {
    "project-name": {
      "folder": "mods/Mod-Template",
      "make_config": "make.json"
    }
  }
}
```

4. Configure ADB path if you have problems with connections.