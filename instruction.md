Can someone take a look at WareSpace? I've been using it to track stock for my shop, and the numbers have gotten bad enough that I don't trust anything it tells me anymore.

Yesterday I received a shipment of 1 unit priced at $19.99, just a single item to test something, and the bin's running total came out to $19.98 instead. A cent short. It happens every time I try it with a price like that, not occasionally, so it's consistent, which almost makes it worse because I can't just chalk it up to a fluke.

The bigger issue is with transfers between bins. I moved 2 units from Bin A over to Bin B, expecting Bin A's count to go down by 2 and Bin B's to go up by 2, the way it's supposed to work. Instead Bin A gained the stock and Bin B lost it. Completely backwards. On top of that, neither bin's numbers actually updated on the screen when I did the transfer. I had to refresh the whole page before either capacity showed what had actually happened, even though I could tell (checking through the browser's network tab afterward) that the transfer itself had gone through fine on the backend. It's just not reflected anywhere until you reload.

There's also a SKU I archived last week because we stopped carrying that particular item, and I specifically remember archiving it thinking that would free up the capacity it was using. It didn't. It's still sitting there, still counted, like archiving it did nothing at all.

The delete button is where I really started losing patience with this thing. Clicking it does absolutely nothing. The item just stays in the list no matter how many times I click, and I tried a lot of times before giving up. Then, separately, I noticed the button itself isn't even rendering where it should be. Instead of sitting next to its own item, it jumps out of the row entirely and lands up in the corner of the page. If you have more than one item, all of their delete buttons pile up on top of each other in that same spot, like they're all trying to occupy the same handful of pixels.

One more thing, smaller than the others but still worth mentioning. My mouse has been double-clicking on its own for a couple weeks now (I think the switch inside it is wearing out), and that's actually how I discovered that hitting "Receive Stock" twice in quick succession logs the same shipment twice instead of just once.

<img src="/app/problem_assets/broken.png" alt="a delete button escaped its row and jumped to the corner of the page" width="900" />

<img src="/app/problem_assets/target.png" alt="the delete button correctly positioned inside its own item row" width="900" />
