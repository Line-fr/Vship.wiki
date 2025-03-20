vspapi->registerFunction("BUTTERAUGLI", "reference:vnode;distorted:vnode;intensity_multiplier:float:opt;distmap:int:opt;gpu_id:int:opt", "clip:vnode;", butter::butterCreate, NULL, plugin);

