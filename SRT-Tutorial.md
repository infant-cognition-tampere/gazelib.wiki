    import gazelib
    a = gazelib.containers.CommonV1("commondata.json")
    a.get_event_by_tag()
    a.list_tags()
    a.slice_by_tag('icl/experiment/reaction/period/target')
    b = a.slice_by_tag('icl/experiment/reaction/period/target')
    import gazelib.visualization
    import gazelib.visualization as gvis
    gvis.common.render_overview(b)
    gvis.common.render_overview(b, "overview.html")
    c = b.slice_first_microseconds(1000000)
    gvis.common.render_overview(c, "overview.html")
    from gazelib import models as m
    m.saccade.fit(c)
    d = m.saccade.fit(c)
    c.convert_to_unix_time(3879493)
    c.get_time_reference
    c.get_time_reference()
    b = a.iter_slices_by_tag('icl/experiment/reaction/period/target')
    g = [slice.slice_first_microsecond() for slice in b]
    g = [slice.slice_first_microseconds(1000000) for slice in b]
    i = [m.saccade.fit(p) for p in g]
    for command in In:print command