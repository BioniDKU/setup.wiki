# TL;DR
BioniDKU **converts** your Windows 10 installation to an **IDKU** - a term stands for the Windows customization that **hides all the differences between the various versions Windows 10**, with the purpose of challenging the user to guess the version they have as they use the IDKU. 

# Starting point

### What type of software is this?
BioniDKU is a **Windows customization** software, aiming to turn it into something called an **"IDKU"**. The rest of this wiki page will be about explaining that, so keep on reading. 

### What to know to understand the term "IDKU"
Before I can explain the "IDKU" term, you will need to understand the concept of **"Windows 10 versions"**. It is the foundation block that makes up this term and will answer most of your questions regarding its existence. The first half of this wiki page will talk about this topic. 

# Foundation blocks

## The Windows 10 family 

### What all of us knew about
As any computer software and operating systems, Windows has "versions". For over 3 decades now, when talking about "Windows versions", people have been referring to the **Windows RELEASES** (keep this word in mind), such as Windows 95, 98, XP, 7, 8, 8.1,... 

And of course, as any computer software and OSes, Windows's got imperfections and incompletions. Often times, during the first years of a Windows release's lifecycle, Microsoft would release an "improved" version of that release as an update. This was commonly known as "Service Packs", as in "Windows XP Service Pack 3", "Windows 7 Service Pack 1". For Windows 8, it was the Windows 8.1 update. 

However, *all of this has changed* with **Windows 10.**

### What most of you probably didn't know about 
Windows 10 followed an entirely new lifecycle model called **"Windows-as-a-Service (WaaS)"**. Long story short, instead of a release every few years and "Service Packs" in between, we got something called "Semi-Annual Feature Updates". Basically every spring and fall of a year, Microsoft would push out a big update that (for most cases) changes the OS completely from the ground up while adding new features and APIs, all under the name "Windows 10". Such updates are called "**versions** of Windows 10", and this is what this wiki will refer to as "Windows versions" (see why I told you to remember the word "releases" from earlier? 

This whole WaaS model meant that for the longest time, Windows 10 was considered the "last release of Windows", as from that point on there would only be Feature Updates (new versions) that refreshes the release twice a year. And thanks to that, a total of **14 versions** were released, with their names being: 
| Version | OS Build |   Release time   |
| --------| -------- | ---------------- |
| 1507    | 10240    | July 2015        |
| 1511    | 10586    | November 2015    |
| 1607    | 14393    | August 2016      |
| 1703    | 15063    | April 2017       |
| 1709    | 16299    | October 2017     |
| 1803    | 17134    | April 2018       |
| 1809    | 17763    | October 2018     |
| 1903    | 18362    | May 2019         |
| 1909    | 18363    | November 2019    |
| 2004    | 19041    | May 2020         |
| 20H2    | 19042    | October 2020     |
| 21H1    | 19043    | May 2021         |
| 21H2    | 19044    | November 2021    |
| 22H2    | 19045    | October 2022     |

(All of this have once again changed when Windows 11 came to existence, but that's another story). 

### OS Build? 
Ah, so you have noticed I have added something I didn't talk about, and that's because this is yet another aspect of Windows when it comes to versioning (yes, Windows development is very, VERY complicated). 

Since '95, Windows has never had a consistent release naming scheme (the "Windows version" that people usually talk about like I said above). To keep track of the development progress, Microsoft uses what's called "Build number" as the version control system for the OS. 

But first, **what is a Build**? 

When you compile a software from the source code into its final form, the output of that process is called a *software build*. As Windows is continuously developed, the process is iterated over and over again, creating new builds, which are then numbered. From what I understand, the builds are often numbered in a count-up order. And the numbering isn't subjected to any release nor development cycle (they won't reset back to 0 after let's say Windows 7 came out), they just continue to count up as the development continues through releases and versions. 

Naturally, this number doesn't have that much meaning to the average customer. In fact, it is not even meant to be shown to the user (as all they will only remember is what release of Windows they are having, not some random number). However, when Windows 10 was just around the corner, Microsoft introduced the "[Windows Insider Program](https://en.wikipedia.org/wiki/Windows_Insider)" - The open beta program for Windows. This meant that the public could then get a closer look at the development of the OS, and the "build number" term has became an essential thing to know about (because THAT is how you are going to identify each beta releases - which are called "Insider builds"). 

**So how does this build number thing relate to the versions I just showed in the table above?**

...