
Subpackage `gazelib.conversion` provides methods to convert data between formats, mainly from various CSV-based formats to gazelib/common/v1. The following example shows how to convert a gazedata file from icl/project/gazelibfixtures to gazelib/common/v1:

    # In icl/project/gazelibfixtures, the data needs to be collected from multiple files.
    # Also, some info has been implicit and needs to made explicit (e.g. the used trial configuration).
    src_file = 'experiment.gazedata'
    exp_file = 'experiment-config.json'
    trial_config_name = 'shift'

    # Under conversion, each organization (icl) can have multiple source formats (gazelibfixtures).
    # A format can have multiple target formats (common).
    c = gazelib.conversion.icl.gazelibfixtures.common.convert(src_file, exp_file, trial_config_name)

    # c is a gazelib.containers.CommonV1 object. You can for example save it as JSON:
    c.save_as_json('experiment.common.json')