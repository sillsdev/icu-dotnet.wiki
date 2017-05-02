# Making a minimal build of Icu4C (such as MinimumStaticallyLinked58)

Example describes what I did to make MinimumStaticallyLinked58. Change 58 to whatever version you are making.

1. Clone the Icu4C project (https://github.com/sillsdev/icu4c.git) if you don't already have it.
2. Find the tag for the ICU version you want to base on, e.g., release58-1.
3. Check it out and make your branch (e.g., MinimumStaticallyLinked58)
4. Open solution...I used source/allinone/allinone.sln. (Had to tell VS2017 not to update projects or change tools version.)
..i Since I had problems later, I tried a build at this point. Build all on the solution eventually succeeded. It added 3910 new files to git!
..i Added .gitignore with the following rules:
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

Todo: figure out what to do instead.

8. Build ICU VS solution in *icu/source/allinone/allinone.sln*.
    - Choose Configuration **Release** and Target Platform **Win32**.  There will be errors about "tstfiles.mk not found" that can be ignored.

Todo: that has various errors in ICU58, some possibly to do with the missing data.
Another group seem to be because  UCONFIG_ONLY_HTML_CONVERSION is #defined without a value; I changed it to 1. That actually fixed more than I expected, leaving only three errors. Don't know why any of these should be there if the tagged release58-1 build was working.

9. Do something to validate the results. Todo: what?? How to run unit tests for this project? Do we expect all to pass or only some with our limited data set? Any other testing that should be done?

10. Something additional is presumably needed to turn some part of the build's output into a nuget package and publish it.
Todo: figure out what.

11. Edit the ReadMe.md at the project root to list the new long-running branch. Todo: in what branch should it be edited to actually show up on the web page?