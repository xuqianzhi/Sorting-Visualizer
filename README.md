# Sorting Visualizer

**[Open the interactive demo](https://xuqianzhi.github.io/Sorting-Visualizer/)**

Watch five sorting algorithms rearrange a row of bars. Each bar represents a number. Try **Insertion Sort** with a small set of bars, then switch to **Merge Sort** and watch how the ordered groups form.

## What to look for

| Algorithm | Pattern on screen |
| --- | --- |
| [Insertion sort](src/model/InsertionSort.js) | An ordered section grows from the left as each new bar slides into place. |
| [Bubble sort](src/model/BubbleSort.js) | Neighboring bars swap, moving larger values toward the right. |
| [Merge sort](src/model/MergeSort.js) | Short sorted runs combine into progressively longer runs. |
| [Quick sort](src/model/QuickSort.js) | A pivot separates smaller and larger values before each side is sorted. |
| [Heap sort](src/model/HeapSort.js) | The smallest remaining value comes out of a min-heap and fills the next position. |

Set the size from **8 to 200 bars** and the playback speed from **1× to 16×** before starting. Choose **Pause** to inspect a step, **Continue** to resume, or **Stop and Reset** for fresh data. The finished bars turn green briefly before a new array appears.

## How playback works

The [algorithms](src/model/) record a sequence of bar updates. The [React controller](src/controller/SortingVisualizer.jsx) plays them back with timers and tracks the current step so it can resume after a pause. The [stylesheet](src/view/SortingVisualizer.css) defines the layout.

## Run locally

This project uses React 17 and Create React App 4. From the repository root, install the dependencies and start the development server.

```sh
npm install
npm start
```
