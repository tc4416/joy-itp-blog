---
title: "WebTool: final"
draft: false
---
#### Identify a specific set of users by name and photo.


- Example: members of your screenprinting studio who use [p5.js](http://p5.js) to generate algorithmic designs for printing  
      
    

#### Map out a specific workflow they use as part of their creative process. Ask questions and be specific.
    

- Example: How do members of your screenprinting studio do things today?  What is their full end-to-end process for getting inspiration, creating algorithmic or manual designs, splitting those designs into layers for printing, choosing paper, etc.  How do they feel about this process?  Which parts of it are generative, enjoyable and pleasant?  Which parts of it are tedious and frustrating?  What might be a few areas that could be improved through an intervention you might design and build> 
    

#### Propose a tool which engages your specific set of users within their creative workflow.  Your proposed tool might expand their abilities, integrate disparate functions into a single tool, make their workflow more enjoyable, more collaborative, more portable or otherwise allow them to find more joy, ease and satisfaction in their work.  
      
    
#### Build this tool using the web technologies we’ve covered in class as well as any others that feel relevant to your proposal.  Book office hours with me to discuss any specific technical implementation details.  
      
    
#### Use this tool as part of this workflow. Get at least 2 people to use this tool and record their results.  
    



#### Reflect on what you’ve learned in terms of user research, design and technical implementation. How would you - based on the user feedback - improve the tool you’re building moving forward.
    


Jisoo Feedback
File upload can not remove pictures
make picture draggable






----------------------
popup window tutorial:
https://geraldclarkaudio.medium.com/javascript-building-a-pop-up-bae68ea0055b

table API key
https://pvqefdlzijkhafzrmsmy.supabase.co/rest/v1/tool-list

Supabase:
![[Pasted image 20261130235519.png]]

![[Pasted image 20261130235544.png]]
![[Pasted image 20261130235606.png]]
![[Pasted image 20261201014315.png]]

Adding database for image storage
Create a files bucket with policy as public for everyone + add a column "imageURL" to my toollist table 
![[Pasted image 20261201143642.png|345]] ![[Pasted image 20261201143952.png|238]]
So far i have:
![[sharetool.gif]]

fetching image from database. 
I uploaded a file called calendar.png in my database at storage-> files> tool-images to see if I can retrieve it.
![[Pasted image 20261203141347.png]]

before uploading file to supabase i want to change their name
https://pqina.nl/blog/rename-a-file-with-javascript/

![[Screen Recording 2026-12-03 at 10.01.08 PM.gif|560]]