If you need to convert your own data to CommonV1, this tutorial helps you. Here we learn how to create empty CommonV1 container and add environment constants, time series, and events to it. After that we can store the result as gazelib/common/v1 formatted JSON file.

A CommonV1 can be initialized empty:

    import gazelib
    c = gazelib.containers.CommonV1()

If now stored as JSON it would look like this:

    {
        "environment": {},
        "events": [],
        "schema": "gazelib/common/v1",
        "streams": {},
        "time_reference": 0,
        "timelines": {}
    }

The CommonV1 provides 4 methods to insert data: `add_environment`, `add_event`, `add_stream`, and `add_timeline`. You can find their available parameters in [API docs](http://gazelib.readthedocs.org/en/master/gazelib.containers.html). The order in which we use them does not matter, except the timeline must be added before a stream that refers to it.

Let us assume we have collected a following sequence of body temperatures from our participant named 'Axel' in April 18th 2016:

    seconds   temperature
    0         36.8
    60        37.0
    120       37.7
    180       36.5

First we add the constant values like the test subject:

    c.add_environment('participant', 'Axel')

Then we add a timeline. We often name the timeline by the device that produced the times. CommonV1 requires the times to be given in microseconds and therefore we convert them appropriately.

    times_in_micros = map(lambda t: int(t * 1000000), [0, 60, 120, 180])
    c.add_timeline('thermometer', times_in_micros)

Next we add the data column. Note that we refer to the previously created timeline. This way we could add data sequences from multiple devices under the same container but avoid storing many identical time sequences.

    c.add_stream('temperature', 'thermometer', [36.8, 37.0, 37.7, 36.5])

An event has a starting and ending time. For example if the participant started running after 65 seconds and stopped after 150 seconds, this is vital information for ones who analyze or otherwise uses the data. After all, that was the reason why the temperature rose :) The times are given in microseconds.

    c.add_event(['running'], 65 * 1000000, 150 * 1000000)

Last thing is to connect the time values to the global time reference. If we wanted to keep this a secret, we would skip this step. The global time reference is given as microseconds from UNIX epoch. After this, our CommonV1 container understands that value 0 in a timeline is equivalent to a very early morning in April 18th, 2016. Of course in real case we would also provide the exact time of the day.

    import time
    import datetime
    gt = time.mktime(datetime.datetime.strptime('18/04/2016', '%d/%m/%Y').timetuple())
    c.set_time_reference(gt)

Now we have finished inserting data and have a complete CommonV1 container. We can store it as JSON:

    c.save_as_json('experiment.common.json')

This creates a file with following contents:

    {
        "environment": {
            "participant": "Axel"
        },
        "events": [
            {
                range: [65000000, 150000000],
                tags: ["running"],
            }
        ],
        "schema": "gazelib/common/v1",
        "streams": {
            "temperature" {
                "timeline": "thermometer",
                "values": [36.8, 37.0, 37.7, 36.5]
            }
        },
        "time_reference": 1460926800000000,
        "timelines": {
            "thermometer": [0, 60000000, 120000000, 180000000]
        }
    }

That is it. Happy creating :)