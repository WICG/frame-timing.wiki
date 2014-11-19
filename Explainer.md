# The (80-storey) Elevator Pitch

Hitting a smooth 60 frames per second on sites and apps relies on extensive manual testing with developer tools and device labs, and there’s no corresponding APIs available to conduct Real User Measurement (RUM) out in the wild on all your users’ devices.

Imagine you want to track scrolling performance of a listview, or you want to track the frames per second of an important CSS animation in your app, and you want to do so across a whole range of devices and browsers. Today you can’t do that in a reliable way, because every browser has a different architecture, and even if you (ab)use `requestAnimationFrame` to get a number, it’s only going to give you the bird’s eye view of when the renderer thread responded to vsync. It may well be that your bottleneck might be in the compositor thread, which means you’re simply looking in the wrong place. Using `requestAnimationFrame` for timing is also not going to yield CPU time spent, so you have no idea whether you _comfortably_ hit 60fps, or if you were burning a load of CPU time (read: battery draining) and were close to missing frames.

The Frame Timing API is the first step towards fixing our need to track frames per second more reliably, comprehensively, and in a cross-browser way.

# Anatomy of a Frame

A typical frame is made up of both time inside of the renderer thread, and time inside of the compositor thread. In order to achieve a consistent frame rate, typically 60fps, the workload for both threads should be inside the 16.66ms (1 / 60th second) boundary.

![A “typical” frame setup. The renderer thread makes regular commits to the compositor, and all work completes inside of 16.66ms.](https://raw.githubusercontent.com/w3c/frame-timing/gh-pages/images/frame.png)
**_Above: a “typical” frame setup. The renderer thread makes regular commits to the compositor, and all work completes inside of 16.66ms._**

It is, however, possible for the compositor to draw several times without renderer thread commits. This happens when the compositor thread is handling an action, like scrolling the page, that doesn’t require any intervention by the renderer thread.

![The compositor can make draw calls without relying on commits from the renderer thread, as in the case of scrolling the page.](https://raw.githubusercontent.com/w3c/frame-timing/gh-pages/images/frame-no-main-commit.png)
**_Above: the compositor can make draw calls without relying on commits from
 the renderer thread, as in the case of scrolling the page._**

The compositor can also make draw calls if the renderer thread has missed the compositor’s deadline for committing data.

![A long-running renderer thread-based animation. The renderer thread has missed the
compositor’s deadline, so the compositor proceeds with a draw of the last committed frame.](https://raw.githubusercontent.com/w3c/frame-timing/gh-pages/images/frame-long-running-main.png)
**_Above: a long-running renderer thread-based animation. The renderer thread has missed the
compositor’s deadline, so the compositor proceeds with a draw of the last committed frame._**

More draws than commits, then, is either good or bad entirely depending on the action being measured and whether a 1:1 mapping of commit to draw is desirable. For JavaScript-based animations, where a commit is expected per frame, a 1:1 mapping is expected, whereas a CSS-based animation that can proceed without renderer thread commits does not require such a mapping.

# Defining Smoothness

Smoothness isn’t really a single number, unfortunately, and at times it can be pretty subtle to track. For example, in a typical app, a user could scroll, play a video, open a side navigation bar, pop up an animated card, and all of these things should run smoothly for the best possible user experience. Between those actions, however, you have idle time, so you don’t really want to track the fps, because it’s going to skew your stats. You may also have overlapping interactions, and so perhaps individually two visual changes may not cause you to drop frames, but in _combination_ they might.

Because of these subtleties, the browser will never have enough information about your app to make intelligent decisions as to what any given visual change implies, nor how it should be meaningfully measured. Instead, the Frame Timing API gives you the raw data you need to build a custom picture of your app’s performance characteristics during periods of interest, like transitions or interactions.

Smoothness, then, is about tracking the _important statistics for a given period of interest_. For JavaScript animations, which require significant work on the renderer thread, tracking the CPU usage, commits to the compositor, and draws by the compositor are _all_ of significant interest, since any of them could cause battery drain or dropped frames. Something like a drag-and-drop action exemplifies this, as JavaScript-based touch handlers need to track the user’s finger and calculate element positions, and then the renderer thread must commit these changes to the compositor for drawing.

Conversely, animations that are expected to run only on the compositor, such as a CSS transforms-based side navigation expand-and-collapse animation, should not require renderer thread time and, as such, the only significant metric to track would be compositor draws.

The Frame Timing API is designed to expose the pieces of data _you need_ to build the correct view on your project’s performance rather than a magical number that may or may not be useful depending on your use-case.

# Getting Started with the Frame Timing API

The Frame Timing API lets you get records for when the renderer thread committed its data to the compositor, and when the compositor thread drew the frame. Each renderer thread record also contains the amount of CPU time used. 

In the simplest case you can use it to build your own FPS meter, but it can be used to collect data more widely. With Real User Measurement ('RUM') data from your users you could also run your analysis as to which devices are performing well on your site or app, which are not, and where any bottlenecks might me. With some judicious use of instrumentation you could pinpoint exactly which interactions are problematic and start to work on fixes. You could also A/B fixes to see what improvements it makes, and where. Yay for improving your users’ experiences!

You get control over the size of the buffer used to collect records, and an event fires whenever the buffer is full. By default there is a buffer that can accommodate 150 renderer thread commit records (and corresponding compositor draw events), which equates to 2.5 seconds at 60fps.

The code to get frame data is pretty light:

```javascript
// Grab the events since the last clear.
var rendererThreadEvents = window.performance.getEntriesByType(
    "renderer");
var compositeThreadEvents = window.performance.getEntriesByType(
    "composite");
```

## Calculating Smoothness

The important thing here is how to actually calculate smoothness from that data. You are free to calculate medians or averages for all records in the set, whatever’s going to be the most sensible for your project, but here are some good things to look at:

* **How often the renderer thread made commits.** This would tell you if you have a bottleneck on the renderer thread or not. Regular commits at 16.66ms or less means you’re hitting 60fps _on that thread_, and of course the nearer you are to 16.66ms the more time you’re taking per frame, and the less time you’re leaving for the compositor thread to do its work, which should be a cause for concern.
* **How often the composite thread made draws.** Similarly to the renderer thread, you can also detect if you’re spending a long time in compositing before drawing anything to screen.
* **How many draws there were per commit.** For renderer thread-driven animation, (essentially JavaScript-based animation) you’ll want to a 1:1 relationship here, because that means that every frame committed by the renderer thread was drawn by the compositor thread. If the compositor drew _more often_ than there were renderer thread frames, it may indicate that the compositor didn’t receive updates from the renderer thread in a timely manner. 

To get the commit and draw numbers we first need to look through all the records and find out how long we recorded for:

```javascript
function calculateRange(threadEvents) {
  var min = Number.POSITIVE_INFINITY;
  var max = Number.NEGATIVE_INFINITY;

  threadEvents.forEach(function(frame) {

    if (frame.startTime < min)
      min = frame.startTime;

    if (frame.startTime + frame.duration > max)
      max = frame.startTime + frame.duration;

  });

  return max - min;
}
```

Now we can calculate how often the renderer thread made commits:

```javascript
function rendererThreadCommitAverage(rendererThreadEvents) {
  var rendererThreadRange = calculateRange(rendererThreadEvents);
  return rendererThreadEvents.length / rendererThreadRange;
}
```

The same is true for composite events:

```javascript
function compositorThreadCommitAverage(compositeThreadEvents) {
  var compositeThreadRange = calculateRange(compositeThreadEvents);
  return compositeThreadEvents.length / compositeThreadRange;
}
```

Finally if we want to know the number of draws per commit we need to first get the frame data, which means remixing the data a little so that we can see compositor draws for every main thread commit:

```javascript
function regroupCompositeEventsByRendererThreadEvents(
    rendererThreadEvents, compositeThreadEvents) {

  function Frame(rendererThreadEvent) {
    this.rendererThreadEvent = rendererThreadEvent;
    this.drawEvents = [];
  }

  var framesBySourceFrame = {};

  rendererThreadEvents.forEach(function(evt) {
    if (framesBySourceFrame[evt.sourceFrameNumber]){
      return;
    }
    framesBySourceFrame[evt.sourceFrameNumber] = new Frame(evt);
  });

  compositeThreadEvents.forEach(function(evt) {
    // The compositor may be drawing a frame whose renderer thread event
    // we long-ago threw away, so if there's no renderer thread event
    // here to match to just ignore the compositor event.
    if (!framesBySourceFrame[evt.sourceFrameNumber])
      return;
    framesBySourceFrame[evt.sourceFrameNumber].drawEvents.push(evt);
  });

  var frames = [];
  for (var sourceFrame in framesBySourceFrame)
    frames.push(framesBySourceFrame[sourceFrameNumber]);
  
  return frames;
}
```

Now with this data in tow we can find out the minimum, maximum, and median number of draws we made for each commit from the renderer thread:

```javascript
function getNumberOfDrawsPerRendererThreadCommmit(
    rendererThreadEvents, compositeThreadEvents) {

  var minDraws = Number.POSITIVE_INFINITY;
  var maxDraws = Number.NEGATIVE_INFINITY;
  var numDraws = [];
  var frames = regroupCompositeEventsByRendererThreadEvents(
      rendererThreadEvents,
      compositeThreadEvents);

  if (!frames.length)
    return 0;

  frames.forEach(function(f) {
    numDraws.push(f.drawEvents.length);
  });

  // Order the draw count ascending.
  numDraws.sort(function(a, b) {
    return a - b;
  });

  return {
    min: numDraws[0],
    max: numDraws[numDraws.length - 1],
    median: numDraws[Math.round(numDraws / 2)]
  };
}
```

## A quick example

Let’s assume we have a navigation draw that slides out when a user clicks on a menu button. This is something we might choose to track, as it's a key interaction that we don’t want to jank.

```javascript
menuButton.addEventListener('click', function() {

  // Clear out old data for a clean slate.
  window.performance.clearSmoothnessTimings();

  navBar.classList.add('expanded');

});
// On the end of the transition send the data.
navBar.addEventListener('transitionend', reportToAnalyticsAndClear);

```

Assuming the animation completes inside of 150 renderer thread frames, we needn’t change the buffer size. The thread event data is cleared as part of the click handler, and collection begins for the animation. A `transitionend` handler is used to grab the data and beacon it back to an analytics endpoint:

```javascript
/**
 * Grabs the data from the Frame Timing API, figures out how smooth
 * the animation was and beacons it back to Google Analytics.
 */
function reportToAnalyticsAndClearData(e) {

  var name = navBar.classList.contains('expanded') ?
      'expanding' : 'collapsing';
  var smoothness = 0;

  var rendererThreadEvents = window.performance.getEntriesByType(
      "renderer");
  var compositeThreadEvents = window.performance.getEntriesByName(
      "composite");

  var drawData = getNumberOfDrawsPerRendererThreadCommmit(
      rendererThreadEvents,
      compositeThreadEvents);

  // Beacon back, in this case, to Google Analytics.
  ga('send', 'event', 'navBar_' + name,
      'Median draws per commit',
      drawData.median);

  ga('send', 'event', 'navBar_' + name,
      'Renderer Thread Commit Average',
      rendererThreadCommitAverage(rendererThreadEvents));

  ga('send', 'event', 'navBar_' + name, 
      'Compositor Thread Commit Average',
      compositorThreadCommitAverage(compositeThreadEvents));

  // Reset all timings.
  window.performance.clearSmoothnessTimings();
}
```

From this we can now detect if we have a bottleneck in renderer thread or compositor thread. Given the code appears to trigger a CSS animation, and assuming that the effect is achieved by transitioning `navBar`'s `transform` property, the most desirable outcome would be a 60fps animation with near zero utilization of the renderer thread. Since the animation can be managed from the compositor side there is no requirement for a 1:1 mapping of renderer thread commits to compositor draw events.

## Splitting Your Audience

It’s important to note that you could inadvertently skew your numbers if two interactions are instrumented at the same time. For simplicity it is likely worth splitting your audience into groups to ensure you only measure interactions that cannot interfere with or skew one another.

![Split your audience into groups to test independent, non-overlapping interactions.](https://raw.githubusercontent.com/w3c/frame-timing/gh-pages/images/a-b-test.png)
**_Above: split your audience into groups to test independent, non-overlapping interactions._**

If that’s not possible then you should record the start and end times of items of interest, like video playback, scrolling, animations or interactions. Using this you can tag your data based on the user’s activity. Analysis is more complex in these cases because there are now several interactions that were potentially vying for renderer thread and compositor thread time:

![Tag your interaction start and end times with the User Timing API to aid analysis. Here scrolling interactions overlap with video playback, making it more difficult to assess scrolling performance alone.](https://raw.githubusercontent.com/w3c/frame-timing/gh-pages/images/combo-smoothness.png)
**_Above: tag your interaction start and end times with the [User Timing API](http://www.html5rocks.com/en/tutorials/webperformance/usertiming/) to aid analysis. Here scrolling interactions overlap with video playback, making it more difficult to assess scrolling performance alone._**

# Why not include more data?

This document gives an idea of the kinds of things you could use the API for, but it’s far from exhaustive. It also doesn’t preclude changes to the API that could allow for more insight.

In the future it’s conceivable that each type event, compositor or renderer, could contain more detail about what subtask was involved, whether that’s JavaScript execution, style calculations, layer management, painting, or rasterization. That’s a question for developers and vendors to answer together as we see how the API is used and needs to evolve.

# Learn more

* [Latest spec draft](http://w3c.github.io/frame-timing)
* [Github repo](https://github.com/w3c/frame-timing)
* [Video episode from HTTP 203 discussing frame timing](https://www.youtube.com/watch?v=4zoC3eaa9z0&feature=youtu.be)