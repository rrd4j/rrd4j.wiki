# Introduction #

Rrdtool unlike rrd4j's rrd are not portable across plateform like Sparc or Intel. However rrd4j can read (but not write) some on them using a included library called jrrd.

The usage is not direct but jrrd can generated [org.rrd4j.data.Plottable](http://rrd4j.org/site/apidocs/org/rrd4j/data/Plottable.html) that can be injected in [org.rrd4j.graph.RrdGraphDef](http://rrd4j.org/site/apidocs/org/rrd4j/graph/RrdGraphDef.html) or [org.rrd4j.data.DataProcessor](http://rrd4j.org/site/apidocs/org/rrd4j/data/DataProcessor.html)

An simple Example use could be:

    RrdGraphDef gDef = new RrdGraphDef();
    gDef.setStartTime(start);
    gDef.setEndTime(end);
    gDef.setStep(step);

    RRDatabase db =  new RRDatabase(rrdpath);
    DataChunk dc = db.getData(ConsolidationFunctionType.AVERAGE, start, end, step);
    gDef.datasource("ds1", dc.toPlottable("ds1"));

# Importing rrdtool's rrd #

Rrdtool's files can also be directly imported using the RrdDb builder:

    File oldrrd = ...
    RrdDb rrd = RrdDb.getBuilder().setPath("imported.rrd").setRrdToolImporter(RrdDb.PREFIX_RRDTool + oldrrd.getPath()).build();

