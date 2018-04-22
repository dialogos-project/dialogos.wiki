## Internationalization

| file | languages | status |
|------|------|--------|
./com.clt.audio/src/main/java/com/clt/audio/Resources.properties | DE, EN | ok (FR removed)
./com.clt.base/src/main/resources/com/clt/gui/Resources.properties | DE, EN | ok (FR removed)
./com.clt.base/src/main/resources/com/clt/util/Resources.properties | DE, EN | point to resources in gui package
./com.clt.script/src/main/resources/com/clt/script/Resources.properties | DE, EN, FR | ok (FR removed)
./com.clt.speech/src/main/resources/com/clt/speech/Resources.properties | DE, EN, FR | ok (FR removed)
./com.clt.xml/src/main/resources/com/clt/xml/Resources.properties | DE, EN, FR | ok (FR removed)
./Diamant/src/main/resources/com/clt/diamant/DiaMant.properties | DE, EN | ok (FR removed)
./Diamant/src/main/resources/DiaMant_en.properties | EN | obsolete; removed
./plugins/DialogOS_MaryTTSPlugin/src/main/resources/de/saar/coli/dialogos/marytts/plugin/Resources.properties | DE, EN, FR | OK (FR removed)
./plugins/DialogOS_NxtPlugin/src/main/resources/com/clt/dialogos/lego/nxt/Resource.properties | DE, EN | (now in Timo's repo)
./plugins/DialogOS_NxtPlugin/src/main/resources/com/clt/lego/nxt/Fantom.properties | DE, EN | remove (now in Timo's repo)
./plugins/DialogOS_NxtPlugin/src/main/resources/com/clt/lego/nxt/Message.properties | DE, EN | (now in Timo's repo)
./plugins/DialogOS_NxtPlugin/src/main/resources/com/clt/lego/nxt/NiVisa.properties | EN | (now in Timo's repo)
./plugins/DialogOS_NxtPlugin/src/main/resources/com/clt/lego/nxt/NXT.properties | DE, EN | (now in Timo's repo)
./plugins/DialogOS_NxtPlugin/src/main/resources/com/clt/lego/Resources.properties | DE, EN | (now in Timo's repo)
./plugins/DialogOS_PocketSphinxPlugin/src/main/resources/de/saar/coli/dialogos/pocketsphinx/plugin/Resources.properties | DE, EN | (now in Timo's repo)



## Files with foreign copyright

Here is a list of all files in the DialogOS source code which are under copyright that is not ours.

In com.clt.base:
* `com.clt.gui.editor.SyntaxContext`, `com.clt.gui.editor.SyntaxDocument`: Timothy Prinzing, Sun Microsystems; see http://www.comp.nus.edu.sg/~cs3283/ftp/Java/swingConnect/text/editor_kit/editor_kit.html
* `com.clt.gui.table.AbstractTreeTableModel`, `com.clt.gui.table.TreeTable`, `com.clt.gui.table.TreeTableModel`, `com.clt.gui.table.TreeTableModelAdapter`: Philip Milne, Sun Microsystems; see http://www.comp.nus.edu.sg/~cs3283/ftp/Java/swingConnect/tech_topics/tables-trees/tables-trees.html
* `com.clt.gui.plaf.AdobeTabbedPanel`: Jon Lipsky (Apache 2.0 License)
* `com.clt.resources.NativeLibraryLoader`: Adam Heinrich (MIT License); see https://github.com/adamheinrich/native-utils



## Replacing CLT images

| file | size | status |
|------|------|--------|
./com.clt.base/src/main/resources/com/clt/resources/CLT_BackgroundLogo.jpg | 115x72 | com.clt.base/src/main/java/com/clt/gui/AboutDialog.java
./com.clt.base/src/main/resources/com/clt/resources/CLT_BackgroundPattern.jpg | 65x72 | com.clt.base/src/main/java/com/clt/gui/AboutDialog.java
./com.clt.base/src/main/resources/com/clt/resources/MiniCLT.png | 31x31 | used in com.clt.base/src/main/java/com/clt/gui/ApplicationMenuPanel.java

### Unused files
| file | status |
|------|--------|
./com.clt.base/src/main/resources/com/clt/resources/CLT.png | 50x48 | com.clt.base/src/main/java/com/clt/gui/AboutDialog.java (now unused)
./com.clt.base/src/main/resources/com/clt/resources/CLT_Background.jpg | unused
./com.clt.base/src/main/resources/com/clt/resources/CLT_transparent.png | unused
./com.clt.base/src/main/resources/com/clt/resources/TinyCLT.png | unused
./com.clt.base/src/main/resources/com/clt/resources/TinyCLTblack.png | unused
./com.clt.base/src/main/resources/com/clt/resources/TinyCLTwhite.png | unused
./Diamant/src/main/resources/images/CLT.gif | unused
