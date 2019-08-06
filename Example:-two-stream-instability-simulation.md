Let's perform a simulation of a two-stream instability. For this, there is a script called `build_two_stream.py` which creates the sample file as well as the `.json` file. You can set the parameters you prefer. **Note:** for this example, let's pretend you didn't modified it.

1. Open a terminal inside the repository folder.
2. Run the sample script

```bash
$ python3 build_two_stream.py
```

This will create a folder with the name specified in the `output` variable. Inside that folder you can find both the sample and the `.json` file. The sample file is called `two_stream.dat` and the JSON file `sim_two_stream.json`.

3. Run the simulation

```bash
$ ./main electrostatic/sim_two_stream.json
```

4. Plot the energy

```bash
$ python3 plotters/plot_energy.py electrostatic/sim_two_stream.json
```
![Energy](https://github.com/dfrodriguezp/PiCM_cpp/blob/master/example_imgs/energy.png)

5. Plot the phase space in the step 200

```bash
$ python3 plotters/plot_phase_space.py electrostatic/sim_two_stream.json 150
```

![Phase_space](https://github.com/dfrodriguezp/PiCM_cpp/blob/master/example_imgs/step_150_x_.png)