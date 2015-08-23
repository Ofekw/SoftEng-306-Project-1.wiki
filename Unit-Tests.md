All tests can by run by calling `python test.py` (add "-v "for a more descriptive output)
Test results can be viewed in full form from the `tests.log` file.


## Build acceptance tests
These test must all pass to insure the application has launched properly and will be run via the 

| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| Run application using `run.py`  | World map generated | [pass]  |
| | Orchard rows generated | [pass] |
| | Robot Entities run file generated | [pass] |
| | Human Entities run file generated | [pass] |
| | Animal Entities run file generated | [pass] |
| | all generated entities initialized in world file  | [pass] |
| | roscore has started | [pass] |
| | stage has started | [pass] |
| | world map loaded into stage | [pass] |
| | all entities launched | [pass] |

###The following tests assume the all previous build tests have passed

### All Robots
| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| Face Direction Function         | Face South| [pass]|
| | Face East | [pass] |
| | Face North | [pass] |
| | Face South | [pass] |
| Turn Function | Turn Right | [pass] |
| | Turn Left | [pass] |
| Go To XY Function | Move Right | [pass] |
| | Move Left | [pass] |
| | Move Up | [pass] |
| | Move Down | [pass] |
| | Move Diagonal Up then Right | [pass] |
| | Move Diagonal Down then Left| [pass] |
| | Move Diagonal Up then Left | [pass] |
| | Move Diagonal Down then Right | [pass] |
| Go To YX Function | Move Right | [pass] |
| | Move Left | [pass] |
| | Move Up | [pass] |
| | Move Down | [pass] |
| | Move Diagonal Up then Right | [pass] |
| | Move Diagonal Down then Left| [pass] |
| | Move Diagonal Up then Left | [pass] |
| | Move Diagonal Down then Right | [pass] |

### Pickers
| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| Send location to carrier | Picker location updated in carrier array | [pass] |

### Carriers
| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| Receive location from picker | Picker location updated in array | [pass] |

### Worker (human)
| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| Setup | Worker Default Field Setup, Topic Setup | [pass] |

### Visitor (human)
| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| Setup | Visitor Default Field Setup, Topic Setup | [pass] |

### Dog (animal)
| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| Setup | Animal Default Field Setup, Topic Setup | [pass] |

### GUI
| Action  | Expected Result | Result |
| ------------- | ------------- | ------------- |
| GUI Picker Update | Create Picker Xpic.sta file, Check If fields update using that file | [pass] |
| GUI Carrier Update | Create Carrier Xcar.sta file, Check If fields update using that file | [pass] |
| GUI Visitor Update | Create Visitor Xvis.sta file, Check If fields update using that file | [pass] |
| GUI Worker Update | Create Visitor Xwor.sta file, Check If fields update using that file | [pass] |
| GUI Animal Update | Create Visitor Xani.sta file, Check If fields update using that file | [pass] |