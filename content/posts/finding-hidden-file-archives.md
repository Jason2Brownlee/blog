---
date: '2026-12-12T11:09:31+11:00'
title: 'Finding Hidden File Archives'
---

I'm a Quake archivist.

One of my ongoing projects is [QuakeArchiveSearch](https://github.com/Jason2Brownlee/QuakeArchiveSearch), a URL index for Quake files that I crawl and build myself.

Search engines like Google are bad at indexing file listings, especially FTP servers exposed as plain HTML directory pages. There are dedicated FTP search engines, but none of them come close to complete. Meanwhile, plenty of file archives and mirrors are sitting out there on the open web, waiting to be found.

I recently found a method that works really well.

## The method

Search for:

```text
"index of" "filename"
```

Here, `filename` is a common Quake file you know well, such as a later official release of a patch or a popular mod. Pick something that plenty of people would have mirrored.

If you find that filename, you've usually found an archive of Quake files. And where there's some, there's often more: more files, more directories, more FTP mirrors sitting alongside them.

## Variations to try

Different servers format their listings differently, so it pays to vary the query. These all work well:

```
intitle:"index of" "filename"
"parent directory" "filename"
inurl:ftp "filename"
```

- `intitle:"index of"` restricts results to pages whose title is a directory listing, which cuts out a lot of noise.
- `"parent directory"` matches the link that nearly every auto-generated listing includes, catching servers that don't use the "index of" title.
- `inurl:ftp` surfaces listings on FTP hostnames and paths, which is where many of the older mirrors live.

You can also combine them, for example `intitle:"index of" "parent directory" inurl:ftp "filename"`, to narrow things down further.

## What you find

Poking around these mirrors turns up lots of rare files. Many were shared by smaller Quake communities playing niche mods, such as files used for online play and tournaments. Others are university mirrors of old sites that have long since disappeared.

Each discovery is a new source to crawl and index, and each one tends to lead to the next.

If you're hunting for old game files, give it a try.

I'll add this method to my [The Quake Archivist's Handbook](https://jasonbrownlee.me/QuakeArchivistsHandbook/)