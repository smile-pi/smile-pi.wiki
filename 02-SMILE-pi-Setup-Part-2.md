# Introduction

In Step 1 we cloned the SMILE-pi Git Repository to our SD card, so we can continue to work through the various setup scripts contained in that repository that will install the standard load of software onto your image.

You can see and example of the Portal and the software by visiting [smile-pi.github.io](smile-pi.github.io)

**You will need to be logged into your Raspberry Pi, and have the Raspberry Pi connected to the internet via ethernet cable for the following instructions.**
 
## Coding Applications

This will install Snap, Code Monster, Blockly Games and jsLOGO.

```
sh ~/smile-pi/setup_scripts/app_programming_setup.sh
```

## Bible Texts

### English

This will install Bible for Children, the WEB Bible and the ASV Bible Translations.

```
sh ~/smile-pi/setup_scripts/bible_texts_setup.sh
```

### Español



## Miscellaneous Software

Install the Music, Seeds of Empowerment Children's Books from the 1001 Stories Project, and the CK12 Textbooks.

```
sh ~/smile-pi/setup_scripts/music_setup.sh
sh ~/smile-pi/setup_scripts/soe_setup.sh
sh ~/smile-pi/setup_scripts/ck12_setup.sh
```
