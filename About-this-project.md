# TL;DR
BioniDKU **converts** your Windows 10 installation to an **IDKU** - a term stands for the Windows customization that **hides all the differences between the various versions Windows 10**, with the purpose of challenging the user to guess the version they have as they use the IDKU. 

# Starting point

### What type of software is this?
BioniDKU is a **Windows customization** software, aiming to turn it into something called an **"IDKU"**. The rest of this wiki page will be about explaining that, so keep on reading. 

### What to know to understand the term "IDKU"
Before I can explain the "IDKU" term, you will need to understand the concept of **"Windows 10 versions"**. It's what makes up this term and will answer most of your questions regarding its existence. The first sections of this wiki page will talk about this topic. 

# Foundation blocks

## The Windows 10 family 

### What all of us knew about
As any computer software and operating systems, Windows has "versions". For over 3 decades now, when talking about "Windows versions", people have been referring to the **Windows RELEASES** (keep this word in mind), such as Windows 95, 98, XP, 7, 8, 8.1,... 

And of course, as any computer software and OSes, Windows's got imperfections and incompletions. Often times, during the first years of a Windows release's lifecycle, Microsoft would release an "improved" version of that release as an update. This was commonly known as "Service Packs", as in "Windows XP Service Pack 3", "Windows 7 Service Pack 1". For Windows 8, it was the Windows 8.1 update. 

However, *all of this has changed* with **Windows 10.**

### What most of you probably didn't know about 
Windows 10 followed an entirely new lifecycle model called **"Windows-as-a-Service (WaaS)"**. Long story short, instead of a release every few years and "Service Packs" in between, we got something called "Semi-Annual Feature Updates". Basically every spring and fall of a year, Microsoft would push out a big update that (for most cases) changes the OS completely from the ground up while adding new features and APIs, all under the name "Windows 10". Such updates are called "**versions** of Windows 10", and this is what this wiki will refer to as "Windows versions" (see why I told you to remember the word "releases" from earlier? 

This whole WaaS model meant that for the longest time, Windows 10 was considered the "last release of Windows", as from that point on there would only be Feature Updates (new versions) that refreshes the release twice a year, each having a name. And thanks to that, a total of [**14 versions**](https://en.wikipedia.org/wiki/Windows_10_version_history) were released: 
| Version |             Name             | OS Build |   Release time   |
| --------|------------------------------| -------- | ---------------- |
| 1507    | RTM*                         | 10240    | July 2015        |
| 1511    | November Update (NU)         | 10586    | November 2015    |
| 1607    | Anniversary Update (AU)      | 14393    | August 2016      |
| 1703    | Creators Update (CU)         | 15063    | April 2017       |
| 1709    | Fall Creators Update (FCU)   | 16299    | October 2017     |
| 1803    | April 2018 Update            | 17134    | April 2018       |
| 1809    | October 2018 Update          | 17763    | October 2018     |
| 1903    | May 2019 Update              | 18362    | May 2019         |
| 1909    | November 2019 Update         | 18363    | November 2019    |
| 2004    | May 2020 Update              | 19041    | May 2020         |
| 20H2    | October 2020 Update          | 19042    | October 2020     |
| 21H1    | May 2021 Update              | 19043    | May 2021         |
| 21H2    | November 2021 Update         | 19044    | November 2021    |
| 22H2    | 2022 Update**                | 19045    | October 2022     |

<sup><sub>(*) RTM or <ins>R</ins>elease <ins>T</ins>o <ins>M</ins>anufacturing is a term referred to the initial version of an OS release that is sent to device manufacturers for shipping with their devices, usually before the OS is available for retail. Though most people today just "drop" the Manufacturer part and refer to it as the original version (because manufactures do in fact update their shipped Windows 10 as newer versions are out, so technically any version will have an RTM given that is has not have any updates).</sub></sup>  
<sup><sub>(**) When Windows 11 came out in 2021, Microsoft dropped "Semi" from the Semi-Annual releases, meaning both 10 and 11 will only get one feature update every Fall per year. For Windows 10, if nothing changes from the time of writing this, the first annual update for it is also the last feature update ever made to it.</sub></sup>  
All of this have once again changed when Windows 11 came to existence, but that's another story. 

**TIP:** To identify the Windows release (and version) you are on, press `Windows`+`R` and type **`winver`** in the Run box. You should get something like this:  
![image](https://github.com/Bionic-OSE/BioniDKU/assets/44027930/fa5eba61-22b5-4c90-83c3-4eff6871803b)


### (Optional) OS Build? 
Ah, so you have noticed I have added something I didn't talk about, and that's because this is yet another aspect of Windows when it comes to versioning.  
For most of you, understanding there are 14 versions of Windows 10 is probably enough. If you wish to learn more about this aspect of Windows development (which is very, VERY complicated internally), as well as understanding what BioniDKU actually uses to determine the target OS, keep on reading. Otherwise, you can skip this section. 

Since '95, Windows has never had a consistent release naming scheme (the "Windows version" that people usually talk about like I said above). To keep track of the development progress, Microsoft uses what's called "Build number" as the version control system for the OS. 

But first, **what is a Build**? 

When you compile a software from the source code into its final form, the output of that process is called a *software build*. As Windows is continuously developed, the process is iterated over and over again, creating new builds, which are then numbered. 

From what I understand, the builds are often numbered in a count-up order. And the numbering isn't subjected to any release nor development cycle (they won't reset back to 0 after let's say Windows 7 came out), they just continue to count up as the development continues through releases and versions.  
This means that for each release (and so as each version of Windows 10 and 11), there will be what's called a "build range" for it. Every build in this range are development builds that would lead up to the final build in the range - the official release or "RTM" build. For example, Windows 7's build range (according to BetaWiki*) was [6469](https://betawiki.net/wiki/Windows_7_build_6469)-7600. **7600** is the official Windows 7 that is shipped worldwide on October 22nd, 2009**, and every build before that (6469-[7264](https://betawiki.net/wiki/Windows_7_build_7264)) were 7's development builds. Similarly, Windows 10 version 1809 had a range from [17604](https://betawiki.net/wiki/Windows_10_build_17604)-17763, with 17763 being the official October 2018 Update released to the public on October 2nd, 2018 (re-released on November 13th due to issues), and 17604-[17762](https://betawiki.net/wiki/Windows_10_build_17762) being its development builds.  
<sup><sub>(*) This range is 99% not accurate as the development of Windows, for the most part is confidential. The information on BetaWiki are based on publicly known or leaked information and is only used to give you an idea of what I'm talking about.</sub></sup>  
<sup><sub>(**) 7600 was released to manufacturing 3 months before that, July 22nd, 2009 (hence why it's called RTM).</sub></sup> 

**So how does this build number thing relate to the versions I just showed in the table above?** 

It's simple. There is... simply no way to determine the OS release/version by its name. And this is **by design.**  
For every release/version, the development cycle will always start out with only the core changes made to the previous official build, meaning the name **will remain the same** across all those builds until a new name is decided at any point during the cycle, and only builds from then would carry the new name (and the cycle repeats).  
For instance, take 10 v1809 I just mentioned earlier. Builds 17604-[17738](https://betawiki.net/wiki/Windows_10_build_17738) identified themselves as "Version 1803" (the previous version), and this was only changed to "1809" with build [17741](https://betawiki.net/wiki/Windows_10_build_17741). Similarly, the next version, v1903's builds [18234](https://betawiki.net/wiki/Windows_10_build_18234)-[18317](https://betawiki.net/wiki/Windows_10_build_18317) reported their version names as "1809" before being changed to "1903" in build [18323](https://betawiki.net/wiki/Windows_10_build_18323_(19h1_release)). 

So let's say if you were to tell your program to "do this on v1809", you will be picking up **not the official release build (17763)**, but an **ENTIRE RANGE of builds with the name "1809"**, that is 17741-18317*. Therefore, identifying r/vs by using build numbers is the most effective and consistent method, and that's the approach BioniDKU uses.  
<sup><sub>(*) There are builds in between this range that actually reports "1803" instead of 1809. Explaining this would take another paragraph so nah. Now you see what I mean by "VERY complicated" development?</sub></sup> 

## "IDKU" 
### The definition 
With the "versions" out of the way, I can now finally explain what this term means. 

**IDKU** stands for "<ins>**I**</ins> <ins>**D**</ins>on't <ins>**K**</ins>know" <ins>**U**</ins>pdate. It is literally the "IDK" slang that you guys use on social platforms nowadays, plus the "U" from the "Update"s as shown in the Name column of the previous section's table. Simply put, when you say you are using an "IDKU", it means you are using Windows 10 **but don't know what "Update" (version)** it is on, whether it's the Anniversary Update (version 1607), April 2018 Update (v1803), or the May 2020 update (v2004),... and so on. 

### But why? 
All of this was made as a mean of **challenging** Windows enthusiasts like me.  
In other words, it's a random guessing game, but at operating system level. And if you find that making no sense to you, **it's okay**. This piece of software was made **to serve a purpose demanded only by a limited group** of tech nerds, and to be honest, I think the amount of words I put on this page for such a rare product is a little *overkill*.

If there's anything to be carried out from this "challenge game", it is to prove that across all the versions, Windows 10 at its core **has not changed much** and that software and hardware compatibility continues to be a great selling point of this OS release. 