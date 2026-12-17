---
title: "WebTool: final"
draft: false
---
Website Link: https://tc4416.github.io/web-tool-fa26/final/

For the final, I am thinking of making a website that lets people exchange tools and parts, very similar to a website version of the i-have-i-need channel on Discord. A lot of the time, tools and electronic parts that we purchase online come in packs of multiples, and we often don't need that many. I think it would be nice to give the unused drivers and sensors in my toolbox and red bin to people who need them. All the ITP people who are active in the i-have-i-need channel are high-potential users, as well as other ITP/IMA students who do projects involving electronics and physical computing.

![[Pasted image 20261212205455.png|239]]   ![[Pasted image 20261212213434.png|351]]

The process of exchanging parts is relatively simple. People who need parts ask if anyone owns the things they need on a public platform, like the Discord channel, and people who are willing to give out parts reply or direct message them for details about the part. Currently, it is mostly people who need parts posting messages on the channel, and people who own extra stuff don't say they have extra parts until someone needs them.

My tool will be for both people who need things and people who own extra things. Because posting an extra part or requesting a part might be something people do in between work, I want to make sure this tool is very simple, without an overly complicated process. I used HTML, CSS, and JavaScript for the front end, and Supabase for the back end. The layout is relatively simple, I was able to to figure it out with some simple flex boxes in CSS and multiple divs situation. Some new thing I learned is [modal popup window](https://www.w3schools.com/howto/howto_css_modals.asp). Because I want to keep my page minimalistic and clean, I use mostly popup windows when taking input. For the data, Supabase stores everything people submit in a table, including their name, email, tool name, quantity, and whether they have or need the part. Pictures are stored separately in a Supabase storage bucket, and the table saves the path to each picture along with each entry. I also used Supabase's authentication system so people can sign up with their email and password. I didn't have it originally because I felt like having to log in might make people not want to bother to use this tool, but I realized I have to, because when a tool/parts is no longer active, the person who logged it on should have a way to indicate that.

user testing

**Future Improvement**:
- Add image identification feature?
- Add a "note" field
- Add charge/free
- Cross off instead of deleting directly when a tool is taken/a need is fulfilled

----------------------
popup window tutorial:
https://geraldclarkaudio.medium.com/javascript-building-a-pop-up-bae68ea0055b

table API key
https://pvqefdlzijkhafzrmsmy.supabase.co/rest/v1/tool-list

**Supabase**:
![[Pasted image 20261130235519.png|437]]

![[Pasted image 20261130235544.png|366]]
![[Pasted image 20261130235606.png|700]]
![[Pasted image 20261201014315.png]]

**Adding database for image storage**
Create a files bucket with policy as public for everyone + add a column "imageURL" to my toollist table 
![[Pasted image 20261201143642.png|345]] ![[Pasted image 20261201143952.png|238]]
So far i have:
![[sharetool.gif]]

Fetching image from database. 
I uploaded a file called calendar.png in my database at storage-> files> tool-images to see if I can retrieve it.
![[Pasted image 20261203141347.png]]

before uploading file to Supabase, I want to change their name
https://pqina.nl/blog/rename-a-file-with-javascript/

![[Screen Recording 2026-12-03 at 10.01.08 PM.gif|560]]