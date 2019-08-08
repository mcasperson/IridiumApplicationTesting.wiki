# Editor Support
Iridium provides hundreds of steps that are available for use in a feature script. However, knowing what these steps are is a challenge. You can read the source code or example scripts to find out what steps are available, but there is a better way.

# ATOM Editor
The [Iridium Snippets package](https://github.com/mcasperson/iridium-snippets) for the [Atom text editor](https://atom.io) provides a quick way to search the steps that are available for use in an Iridium feature script.

NOTE: See [this support thread](https://discuss.atom.io/t/is-there-any-proxy-settings/710/59) for details of using a proxy with Atom.

Follow these instructions to install the Iridium Snippets package in Atom:

1. Download and install the Atom editor from [here](https://atom.io).
2. Open the Atom editor.
3. Open the **Preferences** menu. The exact location of this menu differs on each OS, but it can be found in the toolbar.

![](https://user-images.githubusercontent.com/160104/62737211-97f58980-ba72-11e9-911c-f916da418e4d.png) 
4. Click the **Install** link, search for the package **iridium-snippets**, and click the **Install** button.

![](https://user-images.githubusercontent.com/160104/62737269-ba87a280-ba72-11e9-916b-c7c5399008c4.png)
5. Click the **Open Config Folder** button.
6. Add the following text to the end of the **styles.less** file, and save the changes.
```
autocomplete-suggestion-list {
  max-width: 150% !important;
  .word {
    max-width: 100% !important;
  }
  // Skip this class if you use the autocomplete-plus package for
  // suggestions other than those provided by Iridium as it removes
  // the description column.
  .right-label {
    display: none !important;
  }
}
```

![](https://user-images.githubusercontent.com/160104/62737313-d3905380-ba72-11e9-82a1-a03e592de7d6.png)
7. Restart the Atom editor.
8. Under a scenario in a .feature file, start typing a sentence like "And I populate". You will see a list of possible steps that can be added to the script. Replace populate with any of the words click, save, select, mouse, open, wait, set, dispatch, dump, delete or press to see the steps that are available for that action.

![](https://user-images.githubusercontent.com/160104/62737331-e014ac00-ba72-11e9-820b-7e27586a1073.png)

If you continue typing after the prefix word of populate, click, save etc without using any spaces, Atom will narrow down the list of snippets matching all the characters. 

For example, if you type "populatedelay", all snippets that start with "populate" and contain the word "delay" are displayed. It is important to not use any spaces though, as the Atom editor does not recognise multiple words as belonging to a single snippet.

![](Screen Shot 2016-07-20 at 12.28.47 PM.png)


## Useful Packages

The [fold-functions](https://atom.io/packages/fold-functions) is quite handy, as it allows you to collapse large test script down to the feature and scenario headings.

![](https://user-images.githubusercontent.com/160104/62737356-ef93f500-ba72-11e9-88fd-f2b7847438c4.png)

## Atom Packages and Proxies
Atom doesn't seem to work very well with proxies, but you can install packages manually.

1. Open `~/.atom/packages` in a terminal or command prompt (the full directory is probably `C:\Users\<username>\.atom\packages` in Windows)
2. Run `git clone https://github.com/mcasperson/iridium-snippets.git`

This will checkout the snippets package directly into Atom, bypassing the need to use the Atom package manager.

# IntelliJ IDEA
Import the sample project from [here](https://github.com/mcasperson/intellij-iridium-example) into IntelliJ. It includes the Cucumber and Iridium dependencies, and with the `Cucumber for Java` plugin installed, means that the Iridium step definitions will be integrated into IntelliJ IDEA's support for feature files.

![](https://user-images.githubusercontent.com/160104/62737405-0c302d00-ba73-11e9-9de1-6d8d62decc76.png)

# Other Tools
The [Tidy Gherkin](https://chrome.google.com/webstore/detail/tidy-gherkin/nobemmencanophcnicjhfhnjiimegjeo/related?hl=en-GB) Chrome extension provides a handy way to autoformat a Gherkin script.

Just be aware that if you test script has a step like this (i.e. a regex with the pipe character):

```
Then I wait "30" seconds for the page to contain the regex "Your Smart (Home & Contents|Home Only|Contents Only) Insurance Quote"
```

this tool will incorrectly format it.