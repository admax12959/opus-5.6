# AGENTS.md: instructions for coding agents in this repo

This is **opus-quant**, a free, runnable desk for turning **Claude Opus 5.6** into a 24/7 research-and-paper-trading team, made by **@MAXdeg0** (https://x.com/MAXdeg0). It follows Roan's article *How to Turn Claude Opus 5.6 Into a 24/7 Autonomous Trader*.

The desk rules are in [CLAUDE.md](CLAUDE.md). They apply to every agent, whatever tool you are.

## Non-negotiables

- **Paper / research only.** Never place real orders. No live exchange keys in this repo.
- **No forecasts.** Write rules; let code test them on raw price data.
- **Exam = data after 2026-11-01.** Test on it, never tune on it.
- **No peeking.** Signals use only data from before the bar they trade on; trades fill on the next bar.
- **Costs everywhere.** 0.1% per side (fees + spread + slippage).
- **Count every try.** Every idea and every change goes into `reports/trials.csv`, failures included.
- **Never edit `risk/`.** The human approves it once; deny rules lock it.
- **Never invent a number.** If it wasn't measured, write "not measured".

## Quick commands

```bash
./scripts/setup.sh                      # venv + deps
python3 data/make_demo_data.py           # synthetic hourly data with an exam split
python3 scripts/fetch_data.py --symbol BTCUSDT --interval 1h   # real public klines (optional)
python3 backtests/run.py data/demo_ETHUSDT_1h.csv 1 2026-11-01
python3 scripts/weekly_review.py
python3 live/run.py --once
python3 -m unittest discover -s tests -v
```

## Quality bar & working process

我希望成品的质量能让靠做这个吃饭的人看了都觉得惊艳。你有足够的时间，我希望你慢慢来。我不会在旁边回答问题，所以创意上的决定请你自己做。

先研究真实事物的参考资料，做出一个能从头到尾跑通的粗略版本。然后把大部分时间花在审视自己的作品并改进它上。把它渲染出来，放大查看，再和参考资料对比。检查连续帧之间是否有闪烁和奇怪的运动。如果是交互式的，就按我会玩的方式去玩。先修掉看起来最差的部分，然后再看一遍。

我会注意到一些小细节，比如一棵树或背景里的水看起来是否假。如果改了几次之后还是哪里不对劲，直接扔掉重做也没关系。

当你觉得做完了，就把那当成初稿。让一个全新的子代理像挑剔的专家一样点评这些画面，然后再完整过一遍。

工作时用快速预览，并留出足够的时间做一次真正清晰的最终渲染。也要仔细检查最终版本，告诉我哪些地方仍然薄弱，或者哪些地方你没能检查。
