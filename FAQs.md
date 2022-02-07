# Why did my points go down?
Your points will be relative to everyone in the pool and based on partials submitted within a 12 hour window.

# How do I set a specific address for payments?
Currently, you'd have to do it through your chia config.yaml,  in payout_instructions.   You will need to use the chia explorer converter.  Then rejoin the pool for it to update.   We'll make the payout address updatable through the website  in future. 

# How do you connect more than 24 drives?
You can remove the harddrive limitations on Windows 10 by mounting your drives to folders. (Disk Management > Change Drive Letters and Paths)

# How is my Netspace calculated, is there a reason why it's less than I actually have? 
The netspace is a calculation based on partials you send to the pool within a specific time limit, in this case 12 hour (subject to change for efficiency) rolling average.

# I won a block. Where is my .25 XCH?
When a farmer in the pool wins a block, the farmer who won the block receives 0.25 XCH.  The Chia blockchain distributes the .25 XCH to the winning farmer and the pool never sees it. The remaining 1.75 XCH is shared among the pool, minus fees, based on the PPLNS system.
