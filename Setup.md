### General Setup

1. Download [StarkSharp](https://github.com/project3fusion/StarkSharp/blob/main/) repository from GitHub.
2. Place StarkSharp folder inside your project.
3. Go to [StarkSharp.Platforms](https://github.com/project3fusion/StarkSharp/blob/main/StarkSharp/StarkSharp.Platforms) and remove other platform folders other than your prefferred platform.
4. Use nuget to add Newtonsoft.Json library from package manager.
5. Go to [StarkSharp.Resources](https://github.com/project3fusion/StarkSharp/blob/main/StarkSharp/StarkSharp.Resources) -> Settings.
6. You can set your specifications in here.

### Godot Specific Setup

1. Follow general setup.
2. If you are using WebGL, you need GodotBrowserManager.cs attached to a node, higher in hierarchy than others.
3. If you are using RPC you need to add GodotRPCManager.cs attached to a node. These are required because of godot's structure.

### Unity Specific Setup

1. Follow general setup.
2. Go to StarkSharp in the toolbar and open StarkSharp SDK Manager.
3. You can set your scene to appropriate platform you will use in here.