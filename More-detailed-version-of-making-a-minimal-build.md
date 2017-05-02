# Making a minimal build of Icu4C (such as MinimumStaticallyLinked58)

Example describes what I did to make MinimumStaticallyLinked58. Change 58 to whatever version you are making.

1. Clone the Icu4C project (https://github.com/sillsdev/icu4c.git) if you don't already have it.
2. Find the tag for the ICU version you want to base on, e.g., release58-1.
3. Check it out and make your branch (e.g., MinimumStaticallyLinked58)
4. Open solution...I used source/allinone/allinone.sln. (Had to tell VS2017 not to update projects or change tools version.)
  1. Since I had problems later, I tried a build at this point. Build all on the solution eventually succeeded. It added 3910 new files to git!
  1. Added .gitignore with the following rules:
```
*.user
// git artifacts
*.orig
// visual studio local artifacts
**/.vs/**

// various things the build process inserts into the source tree in a release build
source/data/out/**
include/unicode/**
**/*.tlog
source/test/testdata/out/**
**/*.exp
**/x86/Release/**
source/extra/uconv/pkgdatain.txt
source/extra/uconv/resources/fr.res
source/extra/uconv/resources/root.res
source/stubdata/stubdatabuilt.txt
```
5. Modify icu/source/common/unicode/uconfig.h: change the line 
```C#
 #define UCONFIG_ONLY_COLLATION 0
```
to
```C#
#define UCONFIG_ONLY_COLLATION 1
```
Simliarly make sure that UCONFIG_NO_LEGACY_CONVERSION is defined to be 1.

6. Modify icu/source/i18n/sharedpluralrules.h: change the destructor of SharedPluralRules to
```C#
virtual ~SharedPluralRules() { delete ptr; }
```

At this point, building produces icudt58.dll 24.9M; compare to ICU54.net shippped with libpalaso, 938kb.
(icuin58.dll is 486kb, compare to icuin54.dll 527kb; icuuc58.dll 986kb, compare to icuuc54.dll 1.05mb).
We still need to get that data down a lot!	

7. Customize ICU's data. This is the main step that really minimizes the size. The original instructions say to use the tool at http://apps.icu-project.org/datacustom/index.html to generate a data file (deselect everything except Collators/coll/ucadata.icu), get the resulting data file and extract it to icu/source/data/in. This isn't possible any more because the tool at that URL is not being maintained after version 5.7.

Todo: figure out what to do instead. The old instructions say to use the tool at [Customize](http://apps.icu-project.org/datacustom/index.html) and deselect everything optional except Collators/ucadata.icu. The version 57 tool estimates this will produce a data file size of 760K, which is actually an improvement over version 54. How else can we achieve this?
Note that the make process for this file (in source/data/makedata.mak, the interesting bit starts around line 167. If source/data/in/icu58_.pkg exists, it builds from that; this is the output we should have generated from the customization tool. Failing that it looks for a series of source/data/ucm*.mk files, and includes whatever is present.
  1. sets UCM_SOURCE to ibm-37_P100-1995.ucm ibm-1047_P100-1995.ucm. Comments strongly recommend always including these.
  1. Looks for source/data/mappings/ucmcore.mk. If found and included, this sets UCM_SOURCE_CORE to a list of converters we want to exclude. Then main makefile appends this to UCM_SOURCE.
  1. Looks for ucmfiles.mk.  This defines UCM_SOURCE_FILES to an even longer list (of converters we don't want).
  1. Looks for ucmebcdic.mk. This sets UCM_SOURCE_EBCDIC and main makefile appends to UCM_SOURCE
  1. Looks for ucmlocal.mk. This doesn't exist. But comments in ucmfiles.mk indicate that it should be added in order to customize the list. If it sets UCM_SOURCE, this will override all that has been done before.
  1. Based on this, I made a ucmlocal.mk which sets UCM_SOURCE to the two original files.
  1. They also recommend deleting ucmebcdic if not building ebcdic converters. But we do have a couple, and I don't want to mess with original source files more than I must. Keeping for now.
  1. Next it looks for source/data/brkiter/brkfiles.mk and brklocal.mk. Simlilarly, brkfiles.mk describes how to make a brklocal.mk which overrides this and includes no break iterators. I did this.
  1. Next it looks for source/data/locales/resfiles.mk and reslocal.mk. The files here appear to correspond to the Collators options in the customizer. So we want just ucadata.icu. Can't find anything corresponding to that in resfiles.mk. It may relate to the root.res file which makedata.mak includes if GENRB_SOURCE is defined. To make sure it is defined I set it to just en.txt.
  1. Next it looks for source/data/curr/resfiles.mk and reslocal.mk. This corresponds to a large block of the miscellaneous data. Made a local which omits it.
  1. Next, source/data/lang/resfiles.mk and reslocal.mk. These are the lang resources in miscellaneous. Made a local to suppress them.
  1. Next, source/data/region/resfiles.mk and reslocal.mk. These are the region resources in miscellaneous. Similar.
  1. Next, source/data/zone/resfiles.mk and reslocal.mk. These are the zone resources in miscellaneous. Similar.
  1. Next, source/data/unit/resfiles.mk and reslocal.mk. These are the unit resources in miscellaneous. Similar.
  1. Next, source/data/coll/colfiles.mk and collocal.mk. These are the collation resources. Similar. Again a root.txt is included unconditionally.
1. Next, source/data/rbnf/rbnffiles.mk.mk and rbnflocal.mk. These are the Rule Based Number Format resources in the customizer. Similar.
  1. Next, source/data/translit/trnsfiles.mk and trnslocal.mk. These are the transliteration resources.Currently only three are included. Decided not to override.
  1. Next, source/data/misc/miscfiles.mk and misclocal.mk. These are the other miscellaneous resources. pool.res, unames.icu, several rfc* files, from the customizer is missing, but others correspond to the misc resources that aren't in another folder.
  1. Next, source/data/sprep/sprepfiles.mk and spreplocal.mk. These are the unit resources in miscellaneous. Similar.

8. Build ICU VS solution in *icu/source/allinone/allinone.sln*.
    - Choose Configuration **Release** and Target Platform **Win32**.  There will be errors about "tstfiles.mk not found" that can be ignored.

Todo: that has various errors in ICU58, some possibly to do with the missing data.
Another group seem to be because  UCONFIG_ONLY_HTML_CONVERSION is #defined without a value; I changed it to 1. That actually fixed more than I expected, leaving only three errors. Don't know why any of these should be there if the tagged release58-1 build was working.

9. Do something to validate the results. Todo: what?? How to run unit tests for this project? Do we expect all to pass or only some with our limited data set? Any other testing that should be done?

10. Something additional is presumably needed to turn some part of the build's output into a nuget package and publish it.
Todo: figure out what.

11. Edit the ReadMe.md at the project root to list the new long-running branch. Todo: in what branch should it be edited to actually show up on the web page?