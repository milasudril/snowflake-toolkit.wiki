# MATLAB/Octave frontend functions

This is a list of all MATLAB/Octave frontend functions. More information about these functions can be obtained through the `help` command.

* `function [img,res]=adda_shadow(points,alpha,beta,gamma,exepath,exename)` -- ADDA file shadow renderer
* `function addaview(points,exedir)` -- visualize a point cloud
* `function [frame_data,N_rows]=frame_data_load(basedir)` -- Loads information about frame data generated during aggregate simulation
* `function [data,N_rows]=aggregates_frame_load_last(basedir)` -- Loads statistics from the last frame
* `function [data,N_rows]=aggregates_frame_load(basedir,frame_number)` -- Loads statistics from a particular frame
* `function aggregates_frames_process(basedir,callback)` -- Processes all frames from an aggregate simulation
* `function aggregates_generate(paramstruct,sync,exepath,exefile)` -- Generates aggregates
* `function [stats]=graupel_generate(paramstruct,exepath,exefile)` -- Generates a graupel
* `function vols=ice_load(source,exepath,exename)` -- Loads mesh geometry
* `function coords=mesh_rasterize(ice_file,grid,output_file,exepath,exename)` --Mesh rasterizer
* `function coords=mesh_rasterize_2(ice_file,N,ratio,output_file,exepath,exename)` -- Alternative mesh rasterizer
* `function [img,res]=mesh_shadow(ice_file,alpha,beta,gamma,exepath,exename)` -- Mesh shadow renderer
* `function choice=prototypechoice_create(prototype,probability,deformations)` -- Creates a prototype choice record
* `function prototypechoices_write(file,choices)` -- Stores the prototype choices to file
* `function coords=mesh_rasterize(aggregate,grid,output_file,exepath,exename)` -- Sphere aggregate rasterizer
* `function coords=sphere_aggregate_rasterize_2(aggregate,N,ratio,output_file,exepath,exename)` -- Alternative sphere aggregate rasterizer

#Standalone programs

This is a list of standalone programs within the package. All programs accept the `--help` option With Maike version 0.9 or later, all executables can be found through the command

    maike --list-leaf-targets 2>/dev/null | grep -- '-- [A-Z]' | sed 's/ \* \([0-9a-z_-/]*\) --.*/\1/'

within the code directory. The `sed` part removes the description.

 * `adda_shadow` -- ADDA file shadow renderer
 * `addaview` -- ADDA point cloud visualizer
 * `ctrlctest` -- Test application for CtrlCHandler or SIGINT capture
 * `datadumptest` -- Test application for DataDump (Write)
 * `datadumptestread` -- Test application for DataDump (Read)
 * `graupel_generate2` -- Graupel generator
 * `mergetest` -- Test application demonstrating how to merge particles
 * `mesh_shadow` -- Mesh shadow renderer
 * `prototypechoices_test` -- Test application demonstrating how to load, and store PrototypeChoices
 * `snowflake_generate` -- Snowflake graph assembler
 * `snowflake_simulate` -- Aggregate generator first version (historical?)
 * `snowflake_simulate3` -- The aggregate generator
 * `snowflake_prototype-test` -- Swiss army knife for manipulating ice files
 * `sphere_aggregate_rasterize` -- Rasterizer for sphere aggregates
 * `sphere_aggregate-test` -- Test application for sphere aggregates
 * `taskspawntest` -- Application for measuring the overhead of spawning a thread, and wait for it to finish
 * `xytabtest` -- Test application demonstrating how to load a two-column table into a probability distribution

# File formats

* Graph files `*.flake` are processed by `snowflake_generate`
* Prototype files `*.ice` contains mesh representation of aggregates. Used by snowflake_*
* Sphere aggregate files is the primary output of the graupel generator.

For efficiency, sphere aggregate files and prototype files have their own set of  tools.


# A note on rate parameters in the aggregate generator

 * The `meltrate` constant has the dimension L<sup>3</sup>. This is because the model assumes that the probability of melting an aggregate is proportional to 1/V, where V is the volume. eqn (3.6) in the Master's thesis.

 * The `droprate` constant has the dimension L<sup>-1/2</sup>. This comes from the drag formula, with the drag coefficient set to 1. See  eqn (3.5) and eqn (3.9) in the Master's thesis.