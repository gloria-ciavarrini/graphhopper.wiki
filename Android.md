It is quite simple to make GraphHopper working on Android. (tested on 19th July 2012)

You just need to replace the artifact slf4j-simple in the pom.xml with:

    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-android</artifactId>
        <version>1.6.1-RC1</version>
        <scope>runtime</scope>
    </dependency>

Then execute `mvn assembly:single` on the command line

Use the jar file produced under the target folder (with dependencies!) and copy it into the libs folder of your android application, hit refresh in Eclipse (or use netbeans) and that's it!

Warning: the current Graph implementation loads the full graph into RAM so there is a limit of around 100m^2 (1mio nodes) in order to use less than 32MB RAM. To use bigger road networks you can implement a disc base [Graph](https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/Graph.java) and [a memory bound a* algoritm](http://en.wikipedia.org/wiki/SMA*). Let me know if you need this I'll implement it for you :) !

Here is an example activity I used:

    public class MainActivity extends Activity {

	private Handler handler = new Handler();
	private EditText view;

	@Override
	public void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);

		view = (EditText) findViewById(R.id.editText1);

		Button start = (Button) findViewById(R.id.button1);
		start.setOnClickListener(new OnClickListener() {

			@Override
			public void onClick(View v) {
				new Thread() {
					@Override
					public void run() {
						setMyText("start");
						try {
							Graph g = createGraph();
							setMyText("created graph " + g.getNodes());
							Location2IDFullIndex locIndex = new Location2IDFullIndex(g);
							int fromId = locIndex.findID(49.484186, 8.974228);
							int toId = locIndex.findID(50.541363, 10.880356);
							setMyText("found ids:" + fromId + "," + toId);
							fromId = 1;
							toId = 12;
							Path p = new DijkstraBidirection(g).calcShortestPath(fromId,
									toId);
							setMyText("found path:" + p.distance() + ", locations:"
									+ p.locations());
						} catch (Exception ex) {
						}
					}
				}.start();
			}
		});
	}

	public void setMyText(final String text) {
		handler.post(new Runnable() {

			@Override
			public void run() {
				view.setText(text);
			}
		});
	}

	private Graph createGraph() {
		// Graph g = OSMReader.osm2Graph(new CmdArgs());
		MemoryGraphSafe g = new MemoryGraphSafe(100);
		g.edge(1, 2, 1, true);
		g.edge(1, 4, 1, false);
		g.edge(1, 8, 1, true);
		g.edge(2, 4, 1, true);
		g.edge(8, 4, 1, false);
		g.edge(8, 11, 1, true);
		g.edge(12, 11, 1, true);
		g.edge(9, 12, 1, false);
		return g;
	}

	@Override
	public boolean onCreateOptionsMenu(Menu menu) {
		getMenuInflater().inflate(R.menu.activity_main, menu);
		return true;
	}
    }
