# Urban Myth Post Process

An Unreal Engine post process effect inspired by the game [Urban Myth Dissolution Center (『都市伝説解体センター』)](https://umdc.shueisha-games.com/).

Examples and details of this project can be found here. [Link to blog](https://zenn.dev/nlnnn/articles/2c33ea89605559)

This work is not affiliated with and does not represent the original game, its developer and publisher in any way.

### Usage

* Enable "Plugin Content" for Content Browser in Unreal Engine.

* All post process materials used can be found under PostProcessMaterial folder.

* 2 levels, L_Bright and L_Dark, under Maps folder, contains Post Process Volume with the effects and additional adjustments, for bright scenes and dark scenes respectively. They can be copied to other levels as a quick starting point.

### Compatibility

The effect is developed and tested on Unreal Engine 5.6. Unreal Engine 5.3 and ealier has different Blendable Location options for Post Process Materials, which may lead to differnt visuals.