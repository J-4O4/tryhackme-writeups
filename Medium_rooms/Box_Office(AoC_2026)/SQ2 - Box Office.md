# SQ2: Box Office Write-up

![Picture of the room](/Medium_rooms/Box_Office(AoC_2026)/Screenshots/00_Room.png)
> Link to the room: [SQ2: Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt)

Welcome back to another Side quest write-up. If you missed my previous one, you can check it out [here](https://github.com/J-4O4/tryhackme-writeups/blob/main/Easy_rooms/The-Unwinnable-Game(AoC_2026)/SQ1%20-%20The%20Unwinnable%20Game.md)

This time, the yeti sent us a message, a whole 46 second video! Here is the transcript of what he said:

```txt
“One careless click, and down you all fell,  
Now stuck on my mountain, and freezing as well.  
The trail to the top is a gate that I guard,  
And the key that you crave, I have hidden it hard.  
But I'm feeling quite festive, so here is your start:  
This humble little message is hiding a part.  
So look deep within, it's the game that we play.  
I'll see you up top, or not, either way.”
```

I honestly don't have that much experience with analyzing files, only portable executables (.exe). However, I did watch a lot of youtube ARGs back then :P

My first thought was that there might've been something hidden in the meta data, or maybe hidden audio.

I opened a video editor first, extracted the audio, yet there was no hidden audio track.
I then proceed to check metadata with `exiftool`. Nothing there as well. 

When I was learning about analyzing malware, I learned about a command called `strings` to check for strings in a file. In `.exe` files, it usually revealed which actions a program might make. 
I tried checking the strings of the `.mp4` file and saw this

![Hidden message in mp4](/Medium_rooms/Box_Office(AoC_2026)/Screenshots/01_Hidden-Strings.png)

The riddle kinda confused me for a moment, but then something clicked. With the first bytes, the Yeti probably means the first bytes of the mp4 file, and the `sixty-four runes overwrite` probably means we need to edit the first 64 bytes of the file. That long hex string down there is also 64 bytes. 

I had to research what the first 64 bytes of a mp4 file usually represent. The first 0-31 bytes is the `ftyp` Box, known as the file signature. The following bytes, 32-64 is the second box

Now I knew what the first 64 bytes meant, just not what to do with it. I decided to decode that hex string which was also included in the riddle

![Decoded_hex](/Medium_rooms/Box_Office(AoC_2026)/Screenshots/02_Decoded-hex.png)

If you couldn't tell, that looks like a ELF magic header, found in linux executables. The riddle even says that the "**elf beneath wakes to greet you tonight.**"

Eventually I figured I have to replace the mp4 magic header with the elf magic header, but I need a tool to do that with. I wanted to download **HxD** for that case, but the website was sadly down at the time of writing this write-up. So I went with **[ImHex](https://imhex.werwolv.net/)**. 

After getting familiar with the program, I replaced the first 64 bytes of the mp4 file with the 64 byte ELF stub. 

![Header replaced](/Medium_rooms/Box_Office(AoC_2026)/Screenshots/03_Replaced-header.png)

Until now, I was doing all of that on my main desktop (I know, really stupid). When you work with foreign files, always use a dedicated machine for it. 

I brought the file on a dedicated machine and decided to execute it. I couldn't do that on my machine, as I am running windows, and even if I could, you should NEVER execute foreign files on your main system. As I said, only on dedicated virtual environments

Executing the elf executable resulted in this
![Hidden executed program](/Medium_rooms/Box_Office(AoC_2026)/Screenshots/04_Program.png)

turns out, there was a hidden ELF executable hidden in the mp4 file the whole time. I opened Ghidra to see how that's even possible. Long story short, the ELF header stub contained an entry point that pointed to an offset in the `.mp4` file. Starting from that offset were the instructions for the program. 

Figuring out the flag is just solving this puzzle. It took me a while until I realized that there are only 4 fields where each letter could go. If you want all of the four letters on a letter tile, there is only one possible way to do that. The other fields are simply just not reachable

The final solution would look like this
![Puzzle solved](/Medium_rooms/Box_Office(AoC_2026)/Screenshots/05_Solution.png)

Congratulations, you just crafted a linux executable out of a `.mp4` video file!

## Conclusion

That was a tediously long room, but overall really fun. I noticed myself being really invested into the challenge, trying to figure out what to do next. I never did something like that before, so I learned a lot of new things today. I was completely surprised that you could hide an executable in a normal looking file. I did struggle, but I really wanted to keep going. Interesting room

I'm sorry if this write-up was not as understandable and easy to follow along. As I already stated, I never did stuff like that, so some things I said **might be factually incorrect** or confusing. I still hope this helped you out to a certain degree

See you (hopefully) at the next side quest