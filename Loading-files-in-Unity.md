In the Lua and desktop versions of Caminho, engine and dialogue files are loaded directly from the filesystem, relative to your game's working directory. (See [the wiki](https://github.com/CommonTimeGames/Caminho/wiki/5.-Paths-and-Loaders) for more information).

In Unity, the engine and your dialogue files are loaded as TextAssets from the Resources folder. This is the easiest way to ensure Caminho works across a variety of Unity's deploy targets, such as desktop, mobile, WebGL, and consoles. This has a few implications for how you write dialogue files:

* Engine files are located in **Assets/Caminho/Resources/Engine**. Don't move, rename, or change these files unless you know what you're doing. And if you do, make sure they keep their *.txt extension, so Unity can recognize them.

* Dialogue files should be placed in **Resources/Dialogues**. Note that it doesn't have to be **Assets/Caminho/Resources/Dialogues**; any folder **Resources/Dialogues** inside your Asset folder is fine.

* All Dialogue files should end in *.txt. Otherwise Unity won't include them in your project.

* Assuming your dialogue file "hello.txt" is in **Resources/Dialogues**, you can load it by calling:

```csharp
using Caminho;
...
var engine = new CaminhoEngine();
engine.Initialize();
engine.start("hello")
```

Other than that, the syntax for creating dialogue files is identical.