## Do I need to replot to join a Chia Pool?
Originally, pooling was not supported; therefore, any plots created before that update to include pooling, will not be able to join pools but can still be used to solo farm. In order to use plots in pools, they would have had to be plotted after the update. If your plots were plotted before the update, we would recommend that you replot your plots one by one, so that you may continue to solo farm while you upgrade your old plots to the supported pool plots.

## How do I set a specific address for payments?
Currently, you'd have to do it through your chia config.yaml,  in payout_instructions.   You will need to use the chia explorer converter.  Then rejoin the pool for it to update.   We'll make the payout address updatable through the website  in future. 

## How do you connect more than 24 drives?
You can remove the drive limitations on Windows 10 by mounting your drives to folders. (Disk Management > Change Drive Letters and Paths)

## How is my netspace calculated, is there a reason why it's less than I actually have? 
The netspace is a calculation based on partials you send to the pool within a specific time limit, in this case 12 hour (subject to change for efficiency) rolling average.

## Why did my points go down?
Your points will be relative to everyone in the pool and based on partials submitted within a 12 hour window.

## I won a block. Where is my .25 XCH?
When a farmer in the pool wins a block, the farmer who won the block receives 0.25 XCH.  The Chia blockchain distributes the .25 XCH to the winning farmer and the pool never sees it. The remaining 1.75 XCH is shared among the pool, minus fees, based on the PPLNS system.

## What is Pay-Per-Last N Shares (PPLNS) system?
The system rewards farmers once a block has been found based on two criteria, valid shares (N partials) that are sent within a time window. Difficulty of each valid partial is taken into account. **Note:** that you may lose all your work (shares) if you disconnect from the pool before the block is found.
