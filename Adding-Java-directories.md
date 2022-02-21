By default this toolchain doesn't contain java modules to minimize build time. However, if you need to include a java module into your mod, follow the instructions below. 

[Mod Structure](https://github.com/TMM-Corporation/innercore-mod-toolchain/wiki/Toolchain-Mod-folder-structure)

To add a new one, create a directory in *java* folder and add it to 
*.classpath* file as a new entry:

```xml
<classpathentry kind="src" path="src/java/module_name/src"/>
```

To add *.jar* libraries to classpath and to the compiler, move your library file
to the *lib* directory and add a new entry to the *.classpath* file:

```xml
<classpathentry kind="lib" path="src/java/sample/lib/lib_name.jar"/>
```