# Profiling

> Wer misst misst Mist.

*German saying (Who measures measures rubbish)*

XCOM 2 supports the UDK/UE3 Gameplay Profiler. See [the UDK docs](https://docs.unrealengine.com/udk/Three/GameplayProfiler.html) for an introduction.

The gameplay profiler isn't included in the XCOM 2 SDK distribution. You can download it together with a recent UDK installer, or directly from [here](https://cdn.discordapp.com/attachments/273238884433788928/866943310597586975/GameplayProfiler.exe).

The general workflow is the following:

1) Identify a situation that causes a performance issue.
2) Run the console command `PROFILEGAME 10` to capture a performance profile for the next 10 seconds.
3) Trigger the performance issue within the next 10 seconds.
4) Analyze the resulting profile in `%USERPROFILE%\Documents\My Games\XCOM2 War of the Chosen\XComGame\Profiling\XCom-yyyy.MM.dd-HH.mm.ss.gprof` with `GameplayProfiler.exe`.
5) Find the code that runs too often and takes too long.
6) Fix the code and make everything run awesome 😎 (this step is a bit simplified)

The profile can be captured without the SDK, and analyzed without the SDK even on a different machine!

## Capturing

* Ensure that you're using a `-final_release` Highlander build
  * Workshop releases and Lwotc/CI pre-releases usually are
  * Local Highlander builds must be compiled with the `final release` task!
  * Reason: `log is expensive and will cause spikes where there aren't any in normal gameplay
* Ensure that the game is launched with the following arguments
  * `-review -noredscreens`
  * Reason: ScriptWarnings aren't suppressed without `-noredscreens`, and they're expensive, same as above
* You can vary the recommended 10 seconds a bit
  * Don't capture for too long
  * Running it for minutes with many mods results in a several gigabytes large profile!

## Analyzing

* Find the frame with the spike
* Use "frame function call graph"
* Expand the most expensive calls
* Figure out that `GetClassDefaultObjectByName` can be a bit expensive...

![GetClassDefaultObjectByName](https://i.imgur.com/9sh1Wnc.png)

* Or that we're updating the UI 111 times in one frame and also `GetClassByName` is too expensive...

![GetClassByName](https://i.imgur.com/3O1NnAq.png)

* Or that this causes 24ms of Flash commands...

![flash](https://i.imgur.com/BTnrVMB.png)

Bonus meme:

![dril candles](https://i.imgur.com/r3rL27Y.png)