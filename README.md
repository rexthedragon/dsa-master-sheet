# DSA Master Sheet

Practice **446 LeetCode problems across 30 topics** in a single HTML file. Each problem shows the pattern behind it, a short explanation you can expand, and a Striver lesson to study before you solve it.

| Easy | Medium | Hard | Foundation lessons |
| ---: | ---: | ---: | ---: |
| 116 | 259 | 71 | 25 |

## Quick start

1. Download [DSA-Master-Sheet.html](./DSA-Master-Sheet.html) and open it in your browser. No installation, build step, or server is required.
2. Start with **Foundations** for time and space complexity, Java collections, and algorithm basics, or pick a topic from the sidebar.
3. Click a pattern to reveal the explanation. Open the lesson for a walkthrough or the problem title to practice on LeetCode.
4. Check off the problem when you solve it. Choose **To do** to see what’s left.

The checklist and explanations work offline. Opening LeetCode, take U forward, or YouTube requires an internet connection.

## Try one topic

Open **Sliding windows** and compare what the window needs to remember as the problems get harder.

| Difficulty | Problem | Pattern | What to track |
| --- | --- | --- | --- |
| Easy | [#643 · Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) | Fixed window | The sum of the last `k` elements |
| Medium | [#3 · Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Last seen index | The most recent position of each character |
| Hard | [#76 · Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Required frequencies | How many copies of each required character are still missing |

Press `/` to focus search. Try a problem number like `#643`, a title, a topic, or a pattern. Press `Esc` in the search box to clear it.

## Track your progress

- Filter by difficulty and completion status. The sheet tracks solved problems by topic and overall. Foundation lessons have their own count.
- Switch between dark and light mode using the sun and moon control. The sheet remembers your choice in the current browser.
- Use **Backup** to download a JSON file before moving or renaming the HTML file, changing browsers, or clearing browser data.

Progress is stored in the browser using `localStorage`. It does not sync with LeetCode or across devices. If browser storage is unavailable, use **Backup** before closing the sheet.

To load a backup, choose **Restore** and select the JSON file. **Merge** keeps your current checkmarks and adds the saved ones. **Replace** keeps only the checkmarks in the backup.

## How it works

The curriculum is embedded as JSON in the HTML file. Responsive CSS handles the layout, and vanilla JavaScript powers search, filters, and progress tracking. The app needs no backend or external JavaScript libraries.

## Learning resources

The practice list draws on [RisingBrain’s pattern-wise sheet](https://risingbrain.org/sheet/pattern-wise-sheet) and additional [LeetCode](https://leetcode.com/problemset/) problems. Lessons link to [Striver’s take U forward resources](https://takeuforward.org/prep-hub/strivers-a2z-dsa-sheet). A **Related lesson** uses a different problem to teach the same technique.
