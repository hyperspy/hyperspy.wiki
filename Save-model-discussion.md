# Using nested dictionaries
For all different dataobjects (component, parameters, spectrum, axes_manager, model): implement function which can "convert" the object into a dict, and a function which can recreate the object from the dict. Maybe something in the __init__ functions for each object which passes a stored dict to a function which initializes the object with all the correct values?

    def __init__(..., component_dict=None):
        if component_dict:
            _dict_to_component(component_dict)
        else:
            (normal initiziation)

### Dict structure:
* model dict
    * model metadata
    * components dict
        * component1 dict
            * component data
            * parameters dict
                * parameter1 dict
                * parameter2 dict
                * ...
        * component2 dict
            * component data
            * parameters dict
                * parameter1 dict
                * parameter2 dict
                * ...
        * ...
    * spectrum dict (since a model can only have one spectrum)
    * axes_manager dict
        * navigation axis dicts
            * navigation_axis1 dict
            * navigation_axis2 dict
            * ...
        * signal axis dict

### model_to_dict function:

    def model_to_dict(self, model_name):
        model_dict = {}
        model_dict['metadata'] = self._get_metadata_as_dict()
        temp_component_dict = {}
        for component_index, component in enumerate(self):
            temp_component_dict['component'+str(component_index)] = component._get_component_as_dict()
        model_dict['components'] = temp_component_dict
        model_dict['spectrum'] = self.spectrum._get_spectrum_as_dict()
        model_dict['axes_manager'] = self.axes_manager._get_axes_manager_as_dict()
        np.savez(model_name + ".npz", model_dict = model_dict)