
<body>
    <div id="doc" class="markdown-body container-fluid"><h1 id="self-adaptation-based-on-big-data-analytics--a-model-problem-and-tool" style=""><a class="anchor hidden-xs" href="#self-adaptation-based-on-big-data-analytics--a-model-problem-and-tool" title="self-adaptation-based-on-big-data-analytics--a-model-problem-and-tool"><span class="octicon octicon-link"></span></a>Self-Adaptation Based on Big Data Analytics : A Model Problem and Tool</h1><h2 id="overview" style=""><a class="anchor hidden-xs" href="#overview" title="overview"><span class="octicon octicon-link"></span></a>Overview</h2><p>In this document we give a brief introduction to two two artifacts we have bundled together.</p><p><img src="https://raw.githubusercontent.com/Starofall/CrowdNav/master/banner.PNG" alt=""></p><ul>
<li><strong>CrowdNav</strong> - a simulation based on SUMO and TraCI that implements a custom router that can be configured using kafka messages or local JSON config on the fly while the simulation is running. Also runtime data is send to a kafka queue to allow stream processing and logger locally to CSV.</li>
</ul><p><img src="https://raw.githubusercontent.com/Starofall/RTX/master/banner.PNG" alt=""></p><ul>
<li><strong>RTX</strong> - a tool that allows for self-adaptation based on analysis of real time (streaming) data. RTX is particularly useful in analyzing operational data in a Big Data environment.</li>
</ul><h2 id="getting-started-guide" style=""><a class="anchor hidden-xs" href="#getting-started-guide" title="getting-started-guide"><span class="octicon octicon-link"></span></a>Getting started guide</h2><p>To simplify working with the artifacts, we offer multiple ways to run them and<br>
also worked hard to allow a cross-platform usage on Windows, Linux and MacOS.</p><p>You have the following options when running the artifact:</p><ul>
<li>
<h5 id="running-through-docker"><a class="anchor hidden-xs" href="#running-through-docker" title="running-through-docker"><span class="octicon octicon-link"></span></a>Running through docker</h5>
</li>
</ul><p>The easiest way to have a look into the tool and what it is doing is to use our provided docker containers.</p><p>To use this approach follow the following instructions:</p><ol>
<li>
<p>Get <strong>Docker</strong> running on your OS - <a href="https://docs.docker.com/engine/installation/" target="_blank">Click for Instructions</a></p>
</li>
<li>
<p>The next step is to run <strong>Kafka</strong> as we use this instance for CrowdNav and RTX.<br>
To do this execute the following command. It will start <a href="https://hub.docker.com/r/spotify/kafka/" target="_blank">pre-configured</a> kafka server with the hostname kafka and open the relevant ports.</p>
<pre><code>docker run --name kafka --hostname kafka -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=kafka --env ADVERTISED_PORT=9092 spotify/kafka
</code></pre>
</li>
<li>
<p>Once kafka is running we start <strong>CrowdNav</strong> to run the simulation. Here we offer two options:</p>
<ul>
<li>console mode - where CrowdNav works using console output as long as the container is alive.</li>
</ul>
<pre><code>docker run -it --link kafka:kafka starofall/crowdnav
</code></pre>
<ul>
<li>gui mode - to see what CrowdNav is doing, this mode allows the user to see the SUMO-GUI graphical user interface using VNC.</li>
</ul>
<pre><code>docker run -it -p 6080:6080 --link kafka:kafka starofall/crowdnavgui-docker
</code></pre>
<p>Once the container is running, open the browser to either <code>localhost:6080</code> or <code>(IP of your Boot2Docker):6080</code>.<br>
Here you should see the desktop transmitted over vnc. Once you click the shortcut on the desktop, CrowdNav boots up and the simulation can be started using the play button.</p>
</li>
</ol><ul>
<li>
<h5 id="running-through-vm"><a class="anchor hidden-xs" href="#running-through-vm" title="running-through-vm"><span class="octicon octicon-link"></span></a>Running through VM</h5>
</li>
</ul><p>If you want to take a deeper look into the tool and also want to play around with the configuration files, we provide a VM image that is already pre-configured to have all dependencies and software installed.</p><ol>
<li>Download and import the provided VHD file into your VM provider. Give the VM at least 1GB of RAM to run.</li>
<li>Once the VM is running you have to start kafka using the icon on the desktop. Always click on “open in terminal” and if asked the password is “seam”.</li>
<li>RTX and CrowdNav are already provided on the desktop with additional tooling scripts.<br>
It is recommended to read the readme files provided in these folders. Also run the update scripts to assure you are using the most recent version.</li>
<li>You can run CrowdNav without doing experiments using RTX, but not vice versa.</li>
</ol><ul>
<li>
<h5 id="setting-up-and-running-locally"><a class="anchor hidden-xs" href="#setting-up-and-running-locally" title="setting-up-and-running-locally"><span class="octicon octicon-link"></span></a>Setting up and running locally</h5>
</li>
</ul><p>If you want to use the tool more extensively it is recommended to install it locally.</p><p>To do so follow these instructions:</p><ol>
<li>For Kafka we also propose to use the docker container as described in the text above.<br>
When you are using Boot2Docker you might need to add an entry to your hosts file to link <code>(IP of your Boot2Docker)</code> to the hostname <code>kafka</code>.<br>
If you want to install Kafka manually, please read <a href="https://kafka.apache.org/quickstart" target="_blank">these instructions</a>.</li>
<li>Next step is to install SUMO. The instructions for this are depending on your operating system:
<ul>
<li><a href="http://sumo.dlr.de/wiki/Installing" target="_blank">Official Instructions</a></li>
<li>Please make sure you at least have version 0.27 installed and the env variable <code>SUMO_HOME</code> is set to the sumo folder.</li>
<li>If your distro does offer an older version than 0.27, you have to build SUMO from source using this commands:<pre><code>sudo apt-get install -y build-essential git libxerces-c-dev
sudo mkdir -p /opt &amp;&amp; sudo cd /opt
sudo git clone https://github.com/radiganm/sumo.git
sudo cd /opt/sumo &amp;&amp; sudo ./configure
sudo cd /opt/sumo &amp;&amp; sudo make
sudo cd /opt/sumo &amp;&amp; sudo make install
export SUMO_HOME=/opt/sumo
</code></pre>
</li>
</ul>
</li>
<li>Extract CrowdNav from the archive or download the recent source code from the <a href="https://github.com/Starofall/CrowdNav" target="_blank">CrowdNav Repository</a>.</li>
<li>Make sure you have <code>python 2.7</code> installed.</li>
<li>Run the following commands within the CrowdNav folder:<pre><code>sudo apt-get install libfreetype6-dev libpng-dev # needed for older distros
sudo python setup.py install
</code></pre>
</li>
<li>Now you should be able to run <code>python run.py</code> and see the SUMO interface where you have to start the simulation.</li>
<li>Extract RTX from the archive or download the recent source code from the <a href="https://github.com/Starofall/RTX" target="_blank">RTX Repository</a>.</li>
<li>On Windows you have to manually install <code>numpy</code> and <code>scipy</code>. We provide compiled versions of these libraries and an install script for this at <code>tools/winlibs/install.bat</code>.</li>
<li>Also on older distros installing <code>numpy</code> and <code>scipy</code> can be challenging. Please look <a href="https://www.scipy.org/install.html" target="_blank">here</a> and <a href="https://docs.scipy.org/doc/numpy-1.10.1/user/install.html" target="_blank">here</a> for more information.</li>
<li>Run the following commands within the RTX folder:<pre><code>sudo python setup.py install
</code></pre>
</li>
<li>If everything worked, you can now run experiments - e.g. by using:<pre><code>python rtx.py start crowdnav-sequential
</code></pre>
</li>
</ol><h6 id="special-notes"><a class="anchor hidden-xs" href="#special-notes" title="special-notes"><span class="octicon octicon-link"></span></a>Special Notes</h6><ul>
<li>CrowdNav will not send messages for the first 1000 ticks to let the system stabilize, so please be patient.</li>
<li>Running a RTX experiment that is using Spark can also take some time to bootup.</li>
</ul><h2 id="step-by-step-instructions" style=""><a class="anchor hidden-xs" href="#step-by-step-instructions" title="step-by-step-instructions"><span class="octicon octicon-link"></span></a>Step-by-step instructions</h2><p>Once you have the system installed you can do the following things:</p><h5 id="within-crowdnav"><a class="anchor hidden-xs" href="#within-crowdnav" title="within-crowdnav"><span class="octicon octicon-link"></span></a>Within CrowdNav</h5><ul>
<li>Run the GUI application and inspect that there are cars that are red (controlled by us) and green (send to exploration by us).</li>
<li>See where traffic jams happen and how good the red cars are avoiding them over the time.</li>
<li>Modify the source code of the <a href="http://CustomRouter.py" target="_blank">CustomRouter.py</a> to your own routing algorithm.</li>
<li>If you set <code>kafkaUpdates</code> to <code>False</code> in the <code>Config.py</code> file you can adjust the router with the <code>knobs.json</code> file.
<ul>
<li>Do not forget to revert this if you want to use RTX for running experiments.</li>
</ul>
</li>
<li>Use <code>forever.py</code> to run the simulation in the background forever.</li>
<li>Use <code>parallel.py #n</code> to spawn n processes and let them run for 10.000 ticks for benchmarks and data generation.</li>
</ul><h5 id="within-rtx"><a class="anchor hidden-xs" href="#within-rtx" title="within-rtx"><span class="octicon octicon-link"></span></a>Within RTX</h5><ul>
<li>
<p>Try out all the provided examples (see list of folders starting with crowdnav) by issuing</p>
<pre><code>  python rtx.py start [folder name]
</code></pre>
</li>
<li>
<p>Look at the auto generated diagrams for the experiments</p>
</li>
<li>
<p>Regenerate the diagrams from already run experiments by issuing</p>
<pre><code>  python rtx.py report [folder name]
</code></pre>
</li>
<li>
<p>Change variables in the different <code>definition.py</code> to run other experiments.</p>
</li>
<li>
<p>Implement a custom target system and optimize it.</p>
</li>
</ul><h2 id="further-details" style=""><a class="anchor hidden-xs" href="#further-details" title="further-details"><span class="octicon octicon-link"></span></a>Further details</h2><h3 id="rtx-abstractions" style=""><a class="anchor hidden-xs" href="#rtx-abstractions" title="rtx-abstractions"><span class="octicon octicon-link"></span></a>RTX - Abstractions</h3><p>RTX has the following abstractions that can be implemented for any given service:</p><ul>
<li>PreProcessor - Is used to reduce the volume of Big Data streams.
<ul>
<li>Example: Spark</li>
</ul>
</li>
<li>DataProviders - Defines a source of data to be used in an experiment
<ul>
<li>Example: KafkaDataProvider</li>
</ul>
</li>
<li>ChangeProviders - Communicates experiment knobs/variables to the target system
<ul>
<li>Example: KafkaChangeProvider</li>
</ul>
</li>
<li>ExecutionStrategy - Defines the process of an experiment
<ul>
<li>Example: Sequential, Gauss-Process-Self-Optimizing, Step</li>
</ul>
</li>
</ul><h3 id="rtx-definitionpy" style=""><a class="anchor hidden-xs" href="#rtx-definitionpy" title="rtx-definitionpy"><span class="octicon octicon-link"></span></a>RTX - <code>definition.py</code></h3><p>Experiments in RTX are defined in a seperate folder using a file named <code>definition.py</code>. Here the user can define how an experiment works. It consists of the following segments.</p><pre><code>name = ""
</code></pre><p>Each experiment gets a name that is used to identify itself.</p><pre><code>system = {
    # Defines how to run experiments
    # "sequential"     -&gt; Runs a list of experiments in a sequential way
    #    requires a "experiments_seq" array in the definition.py
    # "self_optimizer" -&gt; Runs a self adaptation algorithm to optimize values
    #    requires a "self_optimizer" object in the definition.py
    # "step"           -&gt; Goes through the range in steps (even on two dimensions)
    #    requires a "step_explorer" object in the definition.py
    "execution_strategy": "",

    # We can install a preprocessor like Spark to reduce data volume
    # "spark" -&gt; Submits a preprocessor to spark to reduce the message volume
    #    requires a "spark" element in the configuration section
    # "none"  -&gt; We directly connect to the data source and do not use a preprocessor
    "pre_processor": "",

    # What provider we use to get data from the running experiments
    # "kafka_consumer" -&gt; Gathers data through listening to a kafka topic
    #    requires a "kafkaConsumer" element in the configuration section
    # "mqtt_listener" -&gt; Gathers data from a MQTT queue
    #    Not yet implemented
    # "http_data_requests" -&gt; Gathers data from doing active http requests to the system
    #    Not yet implemented
    "data_provider": "",

    # What provider we use to change the running experiment
    # "kafka_producer" -&gt; Doing changes by pushing to kafka
    #    requires a "kafkaProducer" element in the configuration section
    # "mqtt_publisher" -&gt; Doing changes by pushing to mqtt
    #    Not yet implemented
    # "http_change_requests" -&gt; Doing changes by calling a http interface
    #    Not yet implemented
    "change_provider": "",

    # Initializes a new state for an experiment
    #   definition: (empty_dict) =&gt; init_state
    "state_initializer": lambda empty_dict: {},

    # All incoming streaming data are reduced
    #   definition: (old_state,new_data) =&gt; new_state
    "data_reducer": lambda old_state, new_data: {},

    # The evaluation function that evaluates this experiment
    # Auto optimizing is trying to minimize this value
    #   definition: (result_state) =&gt; float
    "evaluator": lambda result_state: 0.0,

    # As variables change in the run, this function is used to generate the input
    # of the change provider to apply the new variable.
    #   definition: (variables) =&gt; input_for_change_provider
    "change_event_creator": lambda result_state: {}
}
</code></pre><p>Here the user can define settings of how he wants to run this experiment.<br>
Expecially important are the four functions that the user has to provide to the system to adapt it to its specific target environment - you can see our examples for this in the provided crowdnav experiment folders.</p><pre><code>
# Defines the settings for the modules used in the workflow
configuration = {
    # If we use the Spark preprocessor, we have to define this sparkConfig
    "spark": {
        # currently we only support "local_jar"
        "submit_mode": "",
        # name of the spark jobs jar (located in the experiment's folder) - e.g. "assembly-1.0.jar"
        "job_file": "",
        # the class of the script to start - e.g. "crowdnav.Main"
        "job_class": ""
    },
    # If we use KafkaProducer as a ChangeProvider, we have to define this kafkaProducerConfig
    "kafka_producer": {
        # Where we can connect to kafka - e.g. kafka:9092
        "kafka_uri": "",
        # The topic to listen to
        "topic": "",
        # The serializer we want to use for kafka messages
        #   Currently only "JSON" is supported
        "serializer": "",
    },
    # If we use KafkaConsumer as a DataProvider, we have to define this kafkaConsumerConfig
    "kafka_consumer": {
        # Where we can connect to kafka
        "kafka_uri": "",
        # The topic to listen to
        "topic": "",
        # The serializer we want to use for kafka messages
        #   Currently only "JSON" is supported
        "serializer": "",
    },
}
</code></pre><p>Here the user has to tell RTX the configuration values for the selected providers. If he wants to use spark he also has to add the job_file into the experiments folder and set the <code>job_file</code> and <code>job_class</code> correctly.</p><pre><code># If we use ExecutionStrategy "self_optimizer" -&gt;
self_optimizer = {
    # Currently only "gauss_process" is supported
    "method": "",
    # If new changes are not instantly visible, we want to ignore some results after state changes
    "ignore_first_n_results": 1000,
    # How many samples of data to receive for one run
    "sample_size": 1000,
    # The variables to modify
    "knobs": {
        # defines a [from-to] interval that will be used by the optimizer
        "variable_name": [0.0, 1.0]
    }
}
</code></pre><p>If the user wants to use the <code>self_optimizer</code> strategy, this part is needed to tell RTX which knob should be optimized and in which range (here we optimize <code>variable_name</code> in the range from 0 to 1).</p><pre><code># If we use ExecutionStrategy "sequential" -&gt;
experiments_seq = [
    {
        # Variable that is changed in the process
        "knobs": {
            "variable_name": 0.0
        },
        # If new changes are not instantly visible, we want to ignore some results after state changes
        "ignore_first_n_results": 1000,
        # How many samples of data to receive for one run
        "sample_size": 1000,
    },
    {
        # Variable that is changed in the process
        "knobs": {
            "variable_name": 0.1
        },
        # If new changes are not instantly visible, we want to ignore some results after state changes
        "ignore_first_n_results": 1000,
        # How many samples of data to receive for one run
        "sample_size": 1000,
    }
]
</code></pre><p>If the user wants to use the <code>sequential</code> strategy, this part is needed to tell RTX which experiments should get executed.</p><pre><code># If we use ExecutionStrategy "step" -&gt;
step_explorer = {
    # If new changes are not instantly visible, we want to ignore some results after state changes
    "ignore_first_n_results": 10,
    # How many samples of data to receive for one run
    "sample_size": 10,
    # The variables to modify
    "knobs": {
        # defines a [from-to] interval and step
        "variable_name": ([0.0, 0.4], 0.1),
    }
}
</code></pre><p>If the user wants to use the <code>step</code> strategy, this part is needed to tell RTX which knob values should be tested and in which range (here we test <code>variable_name</code> from 0.0 to 0.4 in steps of 0.1)</p></div>
    <div class="ui-toc dropup unselectable hidden-print" style="display:none;">
        <div class="pull-right dropdown">
            <a id="tocLabel" class="ui-toc-label btn btn-default" data-toggle="dropdown" href="#" role="button" aria-haspopup="true" aria-expanded="false" title="Table of content">
                <i class="fa fa-bars"></i>
            </a>
            <ul id="ui-toc" class="ui-toc-dropdown dropdown-menu" aria-labelledby="tocLabel">
                <div class="toc"><ul class="nav"><li class=""><a href="#self-adaptation-based-on-big-data-analytics--a-model-problem-and-tool">Self-Adaptation Based on Big Data Analytics : A Model Problem and Tool</a><ul class="nav"><li class=""><a href="#overview">Overview</a></li><li class=""><a href="#getting-started-guide">Getting started guide</a></li><li class=""><a href="#step-by-step-instructions">Step-by-step instructions</a></li><li class=""><a href="#further-details">Further details</a><ul class="nav"><li class=""><a href="#rtx-abstractions">RTX - Abstractions</a></li><li class=""><a href="#rtx-definitionpy">RTX - definition.py</a></li></ul></li></ul></li></ul></div><div class="toc-menu"><a class="expand-toggle" href="#">Expand all</a><a class="back-to-top" href="#">Back to top</a><a class="go-to-bottom" href="#">Go to bottom</a></div>
            </ul>
        </div>
    </div>
    <div id="ui-toc-affix" class="ui-affix-toc ui-toc-dropdown unselectable hidden-print" data-spy="affix" style="top:17px;display:none;"  >
        <div class="toc"><ul class="nav"><li class=""><a href="#self-adaptation-based-on-big-data-analytics--a-model-problem-and-tool">Self-Adaptation Based on Big Data Analytics : A Model Problem and Tool</a><ul class="nav"><li class=""><a href="#overview">Overview</a></li><li class=""><a href="#getting-started-guide">Getting started guide</a></li><li class=""><a href="#step-by-step-instructions">Step-by-step instructions</a></li><li class=""><a href="#further-details">Further details</a><ul class="nav"><li class=""><a href="#rtx-abstractions">RTX - Abstractions</a></li><li class=""><a href="#rtx-definitionpy">RTX - definition.py</a></li></ul></li></ul></li></ul></div><div class="toc-menu"><a class="expand-toggle" href="#">Expand all</a><a class="back-to-top" href="#">Back to top</a><a class="go-to-bottom" href="#">Go to bottom</a></div>
    </div>
</body>

</html>
