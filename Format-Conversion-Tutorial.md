
Subpackage `gazelib.conversion` provides methods to convert data between formats, mainly from various CSV-based formats to gazelib/common/v1. The following example shows how to convert a gazedata file from icl/project/gazelibfixtures to gazelib/common/v1:

    src_file = 'experiment.gazedata'
    exp_file = 'experiment-config.json'
    trial_config_name = 'shift'

    c = gazelib.conversion.icl.gazelibfixtures.common.convert(src_file, exp_file, trial_config_name)

    c.save_as_json('experiment.common.json')

Let us go this through a step by step. In the project icl/project/gazelibfixtures, the data is spread and needs to be collected from multiple files. Also, some info has been implicit and needs to made explicit (e.g. the used trial configuration). Therefore we give paths to the required files and required missing info:

    src_file = 'experiment.gazedata'
    exp_file = 'experiment-config.json'
    trial_config_name = 'shift'

Under conversion package, each organization (icl) can have multiple source formats (gazelibfixtures). A source format can have multiple target formats (common). Each target format has a `convert` method that takes our files and other required data and returns a gazelib.containers.CommonV1 object:

    c = gazelib.conversion.icl.gazelibfixtures.common.convert(src_file, exp_file, trial_config_name)

The CommonV1 object `c` is now ready for action. You can for example save it as JSON:

    c.save_as_json('experiment.common.json')