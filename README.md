# CPU Scheduler

A Python simulation of three ways a computer decides which program runs next.

**[Watch it as a race](https://jamarandrade-demos.netlify.app/cpu)**

[![Race cars numbered 1 to 8 on a floodlit track, one for each program](images/demo.jpg)](https://jamarandrade-demos.netlify.app/cpu)

## The three rules

| Rule | How it picks |
|---|---|
| First come, first served | Whoever is first in line goes next |
| Shortest job first | The quickest task goes next |
| Multilevel feedback queue | Everyone gets a short turn, and long tasks move to a slower line |

## Run it

You need Python 3 and nothing else.

```
python3 main.py
```

For each rule, it asks for a time in milliseconds and shows what was running then. At the end, it compares all three on the same eight programs.

## A known mistake

The final table swaps two total times. First come, first served took 643 ms and shortest job first took 664 ms. It also undercounts the waiting time for feedback queues. The web demo shows the corrected numbers, and the code here is what I turned in.

## About

Built for my operating systems class in 2022. The [project report](Project1-JamarAndrade2022.docx) explains the design.

![Diagram of the multilevel feedback queue](https://user-images.githubusercontent.com/96387037/211724714-c02dc214-707a-4a27-9ae0-fc821e23a8bf.PNG)
