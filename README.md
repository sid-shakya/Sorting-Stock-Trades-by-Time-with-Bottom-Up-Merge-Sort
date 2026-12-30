# Sorting-Stock-Trades-by-Time-with-Bottom-Up-Merge-Sort

## Objective
This project builds TradeTimeline, a Python program that puts fake stock trades in time order, from the earliest trade to the latest. Trades often reach a system out of order, and an investment tool needs a correct timeline before it can study the market or train an AI model. Trades that share the same second must keep the order they arrived in, so the program uses a stable sort. The project also measures how the sort time grows as the number of trades increases.

## Skills Learned
- Storing incoming items in a queue with a linked-list queue class and removing them in arrival order
- Making a custom Trade class that compares items by one field only
- Writing a bottom-up merge sort that uses loops instead of recursion
- Keeping equal items in their original order with a stable merge
- Timing a sort over 41 trials per size and summarizing the results with min, max, mean, and confidence intervals
- Using N log N and N² growth rates to judge whether measured times match the expected pattern

## Tools Used
- Python 3.13.14
- IDLE, used to run TradeTimeline.py
- Excel, used to make the growth graph
- Claude and ChatGPT, used as disclosed in the assignment

## Steps

### Part 1: Program Requirements and Relevance
TradeTimeline creates fake trades, each with an arrival number, a time, a stock name, a price, and a number of shares. The program puts each trade in a queue as it arrives, removes the trades in the same order, sorts them by time, and checks two things: whether the trades are in time order and whether trades with the same time kept their arrival order. The trades are fake because real trade data is private and costs money.

### Part 2: Choosing the Sort
Trades arrive out of order, so the program has to sort them. About 100,000 trades in a 23,400-second trading day means roughly four trades per second, so many trades share a time. Merge sort keeps equal items in their original order, which these trades need. Selection sort is faster to write but does not keep equal items in order, and insertion sort keeps order but is too slow at this size. I chose the bottom-up version because it uses loops and no recursion. Merge sort takes about N log N steps, which is roughly 1.7 million steps for 100,000 trades, while the N² sorts would take about 10 billion.

### Part 3: Implementation
Trade.py defines one trade. Its __lt__ method compares trades by time only, so two trades at the same time count as equal.

![Ref 1: Source code from Trade.py, lines 73 to 79, where the __lt__ method compares trades by time only.](images/ref1.png)
*Ref 1: Source code from Trade.py, lines 73 to 79, where the __lt__ method compares trades by time only.*

TradeInbox.py uses the LinkedListQueue class from linked_list_queue.py. Line 35 adds each trade to the back of the line and line 60 takes the oldest trade from the front, so the arrival order is kept.

![Ref 2: Source code from TradeInbox.py, line 35, which adds a trade to the back of the queue.](images/ref2.png)
*Ref 2: Source code from TradeInbox.py, line 35, which adds a trade to the back of the queue.*

![Ref 3: Source code from TradeInbox.py, line 60, which takes the oldest trade from the front of the queue.](images/ref3.png)
*Ref 3: Source code from TradeInbox.py, line 60, which takes the oldest trade from the front of the queue.*

TradeTimeline.py runs the timing experiment. Line 135 starts the stopwatch, line 138 runs the sort, and line 141 reads the elapsed time, so only the sort is timed.

![Ref 4: Source code from TradeTimeline.py, lines 135 to 141, which start the timer, run the sort, and read the elapsed time.](images/ref4.png)
*Ref 4: Source code from TradeTimeline.py, lines 135 to 141, which start the timer, run the sort, and read the elapsed time.*

The bottom-up merge sort and MergeArray classes were reused from M05-51. Line 45 of MergeArray.py takes a trade from the second group only when it is strictly smaller, so equal trades keep their order.

![Ref 5: Source code from MergeArray.py, line 45, which takes from the second group only when it is strictly smaller.](images/ref5.png)
*Ref 5: Source code from MergeArray.py, line 45, which takes from the second group only when it is strictly smaller.*

### Part 4: Demo Run
The program prints its name, my name, my section, and the start date and time. The Part 1 demo sorts 12 trades. The printed output shows the trades before and after sorting, and both checks returned True: the trades are in time order, and trades with the same time kept their arrival order. For example, the six trades at 09:30:01 come out in the exact order they arrived.

![Ref 6: IDLE Shell output showing the program header and the Part 1 demo, with 12 trades before and after sorting and both checks returning True.](images/ref6.png)
*Ref 6: IDLE Shell output showing the program header and the Part 1 demo, with 12 trades before and after sorting and both checks returning True.*

### Part 5: Growth Experiment Data
The growth test ran the bottom-up sort on lists from 10,000 to 100,000 trades, with 41 trials for each size. Each trial created new trades, sent them through the queue, and timed only the sort. The mean time rose from 31.98 ms at 10,000 trades to 562.55 ms at 100,000 trades. The 80,000-trade run had one very slow trial of 1217.78 ms, which the author attributes to other work on the computer at the time.

![Ref 7: IDLE Shell output of the growth experiment, showing 41 trials for each list size from 10,000 to 100,000 trades with min, max, mean, and confidence interval.](images/ref7.png)
*Ref 7: IDLE Shell output of the growth experiment, showing 41 trials for each list size from 10,000 to 100,000 trades with min, max, mean, and confidence interval.*

### Part 6: Order of Growth
The graph plots mean sort time against N log N. The trendline is y = 0.000362x - 26.4273, with an R² of 0.9734. The points are close to a straight line, which fits the O(N log N) growth expected from merge sort. The mean time grew about 18 times from 10,000 to 100,000 trades, which is much closer to the 12.5 times growth of N log N than to the 100 times growth of N². The chart in Ref 8 was rendered from the Word document's chart, so its equation shows more decimal places than Excel would.

![Ref 8: Graph of bottom-up mean sort time against N log N, with a linear trendline y = 0.000362x - 26.4273 and R² of 0.9734.](images/ref8.png)
*Ref 8: Graph of bottom-up mean sort time against N log N, with a linear trendline y = 0.000362x - 26.4273 and R² of 0.9734.*

### Part 7: Reflection
Sorting Trade objects took longer than sorting plain numbers in the earlier assignment, 562.55 ms compared with 227.16 ms at 100,000 items. The author believes this is because each comparison calls the Trade class's __lt__ method. The project showed that a sort that works on plain numbers still needs to be stable when the data contains ties.
