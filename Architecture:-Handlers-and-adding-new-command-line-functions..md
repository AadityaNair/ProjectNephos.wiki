Handlers implement the core command line features for nephos. Each handler implements one feature and only one. For example. `nephos job ...` is implemented by `JobHandler` in [jobs.py].
Each of these handler is [imported] and [called] in the main `nephos.py` file. Each such handler implements few mandatory functions to be able to be actually used by nephos. In order which they are called, those are:
1. `__init__` which optionally accepts the *subcommand* name or the *config* file.
1. `init_with_args` accepts a subparser and initialises the subcommand provided at __init__. This obviously does not run if subcommand has not bee provided before. It also creates any more command line arguments that is required to make the feature work. 
1. `init_with_config` accepts the config and initialises it in the object.
1. `run`. This is the most important part. This recieves the parsed command-line args and reads it to actually run the functionality. 
Any other function implemented is at the whim of the creator.

It may seem that many a functions are provided with overlapping responsibilities. This is mostly to accomodate the case where an handler is invoked, not by nephos.py but by some other part of the program in which case we need not initialise the subcommand and the command line arguments. 

So to actually add a new functionality, create a class that implements the above mentioned functions. Then it should be imported into the main `nephos.py` script and append to the `ActionHandlers` list, initialising it with the appropriate subcommand for the function. Read up on `base.py` for more information. It can be used as a base class for all handlers and provides some basic explanations for each function. Also for an actual working example, have a look at `process.py` 

[jobs.py]: https://github.com/AadityaNair/ProjectNephos/blob/py34-compatibility/ProjectNephos/handlers/jobs.py
[imported]: https://github.com/AadityaNair/ProjectNephos/blob/py34-compatibility/ProjectNephos/nephos.py#L9
[called]: https://github.com/AadityaNair/ProjectNephos/blob/py34-compatibility/ProjectNephos/nephos.py#L22