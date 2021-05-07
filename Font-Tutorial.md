This patch now has the ability to load custom fonts: I'll give a short tutorial here which should work even for anyone unfamiliar with Unity.

Aokana uses the free, inbuilt unity plugin Textmesh Pro (TMP) to render text in game. In this earlier version of both Unity and TMP, TMP is not able to easily convert a .ttf or other font file into the data it requires at runtime, however it _can_ of course do it in the editor. Because of this, we need to download and install the exact version of unity that Aokana was built on so that we can create and then move the data we require in the form of an AssetBundle to Aokana_Data where this patch will use it to override the fonts Aokana has by default.

* First, you will need _exactly_ **Unity 2018.2.9** from https://unity3d.com/get-unity/download/archive.

After you've installed the editor, create a new project. If you're using Unity Hub make sure to select the version we just installed when you create your project.

Now we need to initialize TMP in our project so we can start using it. Navigate to _Window_ on the top navigation bar, then expand _Textmesh Pro_, and finally click _Import TMP Essential Resources_.

Now let's create a font. First find a font file you want to put into the game, I'm using https://software.sil.org/doulos/ which supports extended Latin and Cyrillic characters including diacritics, which the game fonts do not by default. Drag your <font>.ttf file into the unity file explorer so that it gets imported into the _Assets_ folder. It should look something like this:

![](https://i.ibb.co/WPWgzGj/11111-Capture.png)

Now we need to create a font that TMP can use. Navigate to _Window_ and then _Textmesh Pro_ again, but now click on _Font Asset Creator_. A window like this should appear:

![](https://i.ibb.co/x1fr1Rp/111113-Capture.png)

First, in the top left corner, you should see a field called _Font Source_. Check to make sure that it has the name of your font file in it, if it doesn't, then you can add it by simply dragging the font file you just imported to the box that should contain it.

Next, make sure you select an option for _Font Render Mode_, otherwise your editor may crash. I recommend using Distance Field 16 for basic testing (it will most likely be easily readable in game anyway). 

Under _Character Set_ there are a number of options, if you're adding a font meant to be used by a language which writes in the Latin alphabet, you should probably first select ASCII here.

After this setup, we can click _Generate Font Atlas_, and then _Save As_ after it completes (just save it where the file explorer puts you by default). **Make sure to name your asset `font.asset` in this step, as it's the name I am using in the patch to import your font.**

We now have a TMP font asset which holds a texture containing some ASCII characters. If we want to support more of the characters that our font does, we need to begin adding _fallback fonts_. (That is, unless you loaded all of the characters you wanted in the first step by making a comprehensive list, for example something like `AaBbCcDdEeFfGg`...). 

All we need to do to make a fallback font is once again create another TMP font asset with _Window_ ->  _Textmesh Pro_ -> _Font Asset Creator_. Now, use the other options in the _Character Set_ list to add some characters you haven't yet included. For example, using the _Custom Characters_ option, we can make a font which contains a set of Latin letters with diacritics: 

![](https://i.ibb.co/wK4MfhF/111112-Capture.png)

Check you have all the necessary settings as before, generate the atlas, and _Save As_ again. This time, the name doesn't matter because this font will just be referenced by the first font we created.

Now that we have two fonts, click on the first font we created (the one named `font` that the patch loads), and find the _Fallback Font Asset List_ on the inspector to the right. Click the `+` symbol that I've highlighted in the image inside that field, and a new item will populate the list.

![](https://i.ibb.co/23yM1np/111114-Capture.png)

Right now, it's null, but if we drag one of our other font assets into the box it created, we will have set that font as a _fallback_ font for our main font: if a character is not found in the main font's atlas, TMP will check all of the fallback fonts to see if it's defined there instead.

All that's left to do is turn our fonts into an _AssetBundle_. If you click on one of your fonts, you will see a dark section at the very bottom of the inspector on the right called _Asset Labels_. There is a dropdown in the _AssetBundle_ field here: click it and select the _New_ option. **Name the bundle `font` exactly**. It's another name the patch uses to load your font. 

Select any of your other fonts one by one and find the same dropdown: now `font` will be an option in the dropdown, so you can just click that. You do not need to include the .ttf file you imported in this step (it shouldn't break anything if you do though).

Now, create a new folder in the _Assets_ directory using unity and call it _Editor_ (this name is important). Create a new script file in this folder by right clicking after entering it and right clicking, then navigating to _Create_ -> _C# Script_. Name it whatever you want. Now copy this code <Pre><Code>using UnityEngine;
using System.Collections;
using System.IO;
public class Example : MonoBehaviour
{
    IEnumerator LoadFromMemoryAsync(string path)
    {
        AssetBundleCreateRequest createRequest = AssetBundle.LoadFromMemoryAsync(File.ReadAllBytes(path));
        yield return createRequest;
        AssetBundle bundle = createRequest.assetBundle;
        var prefab = bundle.LoadAsset<GameObject>("MyObject");
        Instantiate(prefab);
    }
}</Code></Pre> from https://docs.unity3d.com/Manual/AssetBundles-Workflow.html and just replace everything Unity put in your script by default with it. It should look something like this:


![](https://i.ibb.co/z6FhMty/111117-Capture.png)

Navigate to _Assets_ on the top bar, and there should be an option on the bottom called _Build AssetBundles_, click it.

A folder called _AssetBundles_ will be created: right click somewhere empty in the explorer and click _show in explorer_ to get to your assets folder outside of Unity. Go to the _AssetBundles_ folder here and copy just the extensionless file named `font` here into `.../Aokana/Aokana_Data/`.

Your font should be loaded when you start the game.

![](https://i.ibb.co/0ZP6yrN/111116-Capture.png)







 
