# The Hill

"The Hill" by A. P. Morris was a [Sinclair QL](https://en.wikipedia.org/wiki/Sinclair_QL)
SuperBASIC program published in Popular Computing Weekly in December 1985.
I remember playing it at the time, and later trying to convert it to run on my Atari ST (I'm not sure
I ever finished that project).

![Screenshot of "The Hill"](logo.png)

Forty years on, I have typed in the [listing](mdv1/thehill) from the [original](https://archive.org/details/popular-computing-weekly-1985-12-19) [magazines](https://archive.org/details/popular-computing-weekly-1985-12-26) (see images below), and got it running again on a real QL and on QL emulators.

[Click here](https://tom-e-white.com/thehill/) to play online! Give it a few seconds to load and run.

## How to run

In [Q-emuLator](https://www.terdina.net/ql/q-emulator.html) attach _thehill.zip_ to MDV1, and it will autoboot.

For [sQLux](https://github.com/SinclairQL/sQLux/blob/master/docs/sqlux.md), run

```shell
./sqlux -f sqlux.ini 
```

For an [OqtaDrive](https://oqtadrive.org/):

On the machine running the OqtaDrive server:
```shell
./oqtactl load -d 3 -i /Users/tom/projects-workspace/thehill/thehill.zip
```

Note that `-d 3` attaches the drive as MDV3.

Start the QL and then type:
```
MODE 8
LRUN mdv3_thehill
```

## How to build

To build the zip file:

```shell
cd mdv1; zip ../thehill.zip *
```

To build the floppy image:

```shell
cp ../ql/programs/empty.img thehill.img
```

Then, in Q-emuLator, attach `thehill.zip` to MDV1 and `thehill.img` to MDV2.

```shell
FORMAT mdv2_thehill
WCOPY mdv1_ TO mdv2_
```

To build the web emulator version

In a checked-out copy of sQLux

```shell
cp ../thehill/thehill.img default.img
rm -rf wasm; ./build-wasm.sh
cp wasm/sqlux.* ../thehill
```

Note that index.html is based on the one generated when building sQLux, but changed to remove the controls to load other images, and with https://github.com/gzuidhof/coi-serviceworker added.


## Magazine printouts

![The Hill, Part One](PopularComputingWeekly85121900032.jpg)

![The Hill, Part Two](PopularComputingWeekly85122600030.jpg)
