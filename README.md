<p align="center">
  <img src="research/enf/mark.svg" alt="" width="56" height="46">
</p>

<h1 align="center">monas research</h1>

<p align="center">Reproducible experiments in signal measurement.</p>

<p align="center">
  <a href="https://github.com/musithang/monas-research/actions/workflows/research-tests.yml"><img src="https://github.com/musithang/monas-research/actions/workflows/research-tests.yml/badge.svg?branch=main" alt="Research tests"></a>
</p>

These experiments use small changes in frequency to estimate when a recording started, observe the ionosphere, and compare Bluetooth LE oscillators. They began in [sdrtop](https://github.com/musithang/sdrtop). Live radio capture uses `monasd` from the same project.

## Experiments

| Experiment | Measurement | Reproduce it |
| --- | --- | --- |
| [The hum as a clock](research/enf/README.md) | Estimate an audio recording's start time by matching mains hum to a grid frequency log. | [ENF reference run](research/enf/METHOD.md#reference-run) |
| [The ionosphere, live](research/ionosphere/README.md) | Follow Doppler shifts in shortwave time signals and compare carriers to account for receiver drift. | [Ionosphere reference run](research/ionosphere/METHOD.md#reference-run) |
| [The flaw in the quartz](research/quartz/README.md) | Compare Bluetooth LE carrier offsets and measure how often they agree in a sample capture. | [Quartz reference run](research/quartz/METHOD.md#reference-run) |

## Try it locally

From a clone of this repository, start the ENF demo with Python 3.

```sh
python3 -I research/enf/server.py
```

Open [the ENF demo](http://127.0.0.1:7380/?demo) to recover the known start time of a synthetic clip using recorded grid data. The ionosphere and quartz guides include replay modes for their bundled captures. All three demos can run without radio hardware.

## License and data

The original code and documentation are [MIT-licensed](LICENSE). The [Fraunhofer ISE grid data](research/enf/METHOD.md#make-the-test-material) is CC BY 4.0. The [Natural Earth map data](research/ionosphere/METHOD.md#the-globe) is in the public domain.
