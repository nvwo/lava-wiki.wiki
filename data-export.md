https://docs.lavasoftware.org/lava/data-export.html

Exporting data out of LAVA[¶](#exporting-data-out-of-lava "Permalink to this headline")
=======================================================================================

LAVA supports two methods of extracting data: the [REST API](#rest-api) and [XML-RPC](#xml-rpc). Results are made available while the job is running via the results API. Direct links from the test log UI are not populated until after the job completes, due to performance issues.

In addition to these methods of pulling data out of LAVA, there are also two methods for pushing information about its activity: [notifications](#notification-summary) and [publishing events](#publishing-events).

REST API[¶](#rest-api "Permalink to this headline")
---------------------------------------------------

REST API is available with /api URL. The API is based on [django-rest-framework](https://www.django-rest-framework.org). All of the docs from django-rest-framework apply. LAVA uses token based authentication. To obtain a token POST request has to be made to /api/<version>/token/ endpoint. The request has to contain username and password fields. These are the same as used for web UI authentication. Call returns either existing AuthToken or creates new one. The tokens used for REST API and XML-RPC API are the same objects. Example:

$ curl -d '{"username":"john.doe", "password":"FooBar"}' -H "Content-Type: application/json" -X POST "https://master.lavasoftware.org/api/v0.1/token/"

Reply will contain a token that identifies the user when using the REST API:

{"token":"ezwpm1wytdwwnbbu90e6eo02bligzw21b0ibyc1ikbc19zkin6639f3wodce5u9oc3lndoqn0asfewrw0bclfii4mgtweokrxa0mztohj46n2rdi0qinezsbobfauqf0"}

### v0.2[¶](#v0-2 "Permalink to this headline")

Currently there are 9 endpoints available:

*   /api/v0.2/aliases/
*   /api/v0.2/jobs/
*   /api/v0.2/devicetypes/
*   /api/v0.2/devices/
*   /api/v0.2/permissions/devicetypes
*   /api/v0.2/permissions/devices
*   /api/v0.2/system/
*   /api/v0.2/tags/
*   /api/v0.2/workers/

In addition TestJob object (/api/v0.2/jobs/id/) contains following routes:

> *   logs (/api/v0.2/jobs/<job\_id>/logs)
> *   metadata (/api/v0.2/jobs/<job\_id>/metadata)

Following nested routes are available. The allow for filtering in suites and tests:

*   suites (/api/v0.2/jobs/<job\_id>/suites)
*   tests (/api/v0.2/jobs/<job\_id>/tests)

The results are also available in JUnit, TAP13, CSV or YAML formats at:

*   junit (/api/v0.2/jobs/<job\_id>/junit/)
*   tap13 (/api/v0.2/jobs/<job\_id>/tap13/)
*   CSV (/api/v0.2/jobs/<job\_id>/csv)
*   yaml (/api/v0.2/jobs/<job\_id>/yaml)

#### Extra actions[¶](#extra-actions "Permalink to this headline")

Additional actions are available on the following endpoints with GET request:

*   device dictionary (/api/v0.2/devices/<device\_hostname>/dictionary/)
*   device type health check (/api/v0.2/devicetypes/<device\_type\_name>/health\_check/)
*   device type template (/api/v0.2/devicetypes/<device\_type\_name>/template/)
*   master certificate (/api/v0.2/system/certificate/)
*   worker certificate (/api/v0.2/workers/<worker>/certificate/)
*   worker configuration (/api/v0.2/workers/<worker>/config/)
*   worker environment (/api/v0.2/workers/<worker>/env/)

Additional actions are available on the following endpoints with POST request:

*   device dictionary (/api/v0.2/devices/<device\_hostname>/dictionary/)
*   device type health check (/api/v0.2/devicetypes/<device\_type\_name>/health\_check/)
*   device type template (/api/v0.2/devicetypes/<device\_type\_name>/template/)
*   worker certificate (/api/v0.2/workers/<worker>/certificate/)
*   worker configuration (/api/v0.2/workers/<worker>/config/)
*   worker environment (/api/v0.2/workers/<worker>/env/)
*   job resubmit (/api/v0.2/jobs/<job\_id>/resubmit)
*   job validate (/api/v0.2/jobs/validate)
    
    *   required parameters:
        
        *   definition (string)
        
    *   optional parameters:
        
        *   strict (bool)
        
    

Objects in all endpoints can be filtered and sorted as described in django-rest-framework docs: [http://www.django-rest-framework.org/api-guide/filtering/](http://www.django-rest-framework.org/api-guide/filtering/) Searching is currently disabled.

Examples specific to LAVA objects:

#### Filtering[¶](#filtering "Permalink to this headline")

https://validation.linaro.org/restapi/v0.2/jobs/?health\_check=true

Filtering fields

##### TestJob object[¶](#testjob-object "Permalink to this headline")

*   submitter (can be traversed to [User object](#user-rest-object))
*   viewing\_groups (can be traversed to [Group object](#group-rest-object))
*   description (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   health\_check (bool field)
    
    *   exact
    
*   requested\_device\_type (can be traversed to [DeviceType object](#devicetype-rest-object))
*   tags (can be traversed to [Tag object](#tag-rest-object))
*   actual\_device (can be traversed to [Device object](#device-rest-object))
*   submit\_time (datetime field)
    
    *   exact
    *   lt
    *   gt
    
*   start\_time (datetime field)
    
    *   exact
    *   lt
    *   gt
    
*   end\_time (datetime field)
    
    *   exact
    *   lt
    *   gt
    
*   state (Submitted, Scheduling, Scheduled, Running, Canceling, Finished)
    
    *   exact
    
*   health (Unknown, Complete, Incomplete, Canceled)
    
    *   exact
    
*   priority (integer field)
    
    *   exact
    *   in
    *   lt
    *   gt
    *   lte
    *   gte
    
*   definition (text field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   original\_definition (text field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   multinode\_definition (text field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   failure\_tags (can be traversed to [JobFailureTag object](#jobfailuretag-rest-object))
*   failure\_comment (text field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    *   isnull
    

##### DeviceType object[¶](#devicetype-object "Permalink to this headline")

*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   architecture (can traverse to [Architecture object](#architecture-rest-object))
*   processor (can traverse to [ProcessorFamily object](#processorfamily-rest-object))
*   cpu\_model (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   aliases (can traverse to [Alias object](#alias-rest-object))
*   bits (can traverse to [BitWidth object](#bitwidth-rest-object))
*   cores (can traverse to [Core object](#core-rest-object))
*   core\_count (integer field)
    
    *   exact
    *   in
    
*   description (text field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   health\_frequency (integer field)
    
    *   exact
    *   in
    
*   disable\_health\_check (bool field)
    
    *   exact
    *   in
    
*   health\_denominator (hours, jobs)
    
    *   exact
    
*   display (bool field)
    
    *   exact
    *   in
    

##### Architecture object[¶](#architecture-object "Permalink to this headline")

*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

##### ProcessorFamily object[¶](#processorfamily-object "Permalink to this headline")

*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

##### Alias object[¶](#alias-object "Permalink to this headline")

*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

##### Core object[¶](#core-object "Permalink to this headline")

*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

##### BitWidth object[¶](#bitwidth-object "Permalink to this headline")

*   width (integer field)
    
    *   exact
    *   in
    

##### Device object[¶](#device-object "Permalink to this headline")

*   hostname (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   device\_type (can traverse to [DeviceType object](#devicetype-rest-object))
*   device\_version (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   physical\_owner (can traverse to [User object](#user-rest-object))
*   physical\_group (can traverse to [Group object](#group-rest-object))
*   description (text field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   tags (can traverse to [Tag object](#tag-rest-object))
*   state (Idle, Reserved, Running)
    
    *   exact
    
*   health (GOOD, UNKNOWN, LOOPING, BAD, MAINTENANCE, RETIRED)
    
    *   exact
    
*   worker\_host (can traverse to [Worker object](#worker-rest-object))

##### Worker object[¶](#worker-object "Permalink to this headline")

*   hostname (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   description (text field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   last\_ping (datetime field)
    
    *   exact
    *   lt
    *   gt
    
*   state (Online, Offline)
    
    *   exact
    
*   health (Active, Maintenance, Retired)
    
    *   exact
    

##### Tag object[¶](#tag-object "Permalink to this headline")

*   description (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

##### JobFailureTag object[¶](#jobfailuretag-object "Permalink to this headline")

*   description (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

##### User object[¶](#user-object "Permalink to this headline")

*   group (can traverse to [Group object](#group-rest-object))
*   username (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    
*   email (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

##### Group object[¶](#group-object "Permalink to this headline")

*   name (char field)
    
    *   exact
    *   in
    *   contains
    *   icontains
    *   startswith
    *   endswith
    

#### Nested filtering[¶](#nested-filtering "Permalink to this headline")

It is possible to filter objects using their relations. This is achieved by using double underscore notation from django. Example:

https://validation.linaro.org/restapi/v0.1/jobs/?requested\_device\_type\_\_cores\_\_name\=kirin

In the example above _requested\_device\_type_ comes from TestJob object. It’s a related field of DeviceType. DeviceType contains _cores_ field which is of type Core. Core object contains _name_ field. So the example above queries database for all TestJob objects which requested device type that use cores with name _kirin_.

#### Sorting[¶](#sorting "Permalink to this headline")

https://validation.linaro.org/restapi/v0.1/jobs/?ordering\=start\_time

Sorting fields for TestJob object:

*   id
*   start\_time
*   end\_time
*   submit\_time

Sorting fields for Device object:

*   hostname
*   device\_type
*   device\_version
*   physical\_owner
*   physical\_group
*   description
*   tags
*   state
*   health
*   worker\_host

Sorting fields for Worker object:

*   hostname
*   description
*   last\_ping
*   state
*   health

Sorting fields for Alias object:

*   name

Sorting fields for Tag object:

*   name
*   description

### Creating and modifying objects[¶](#creating-and-modifying-objects "Permalink to this headline")

DjangoRestFramework allows to create and modify objects using POST and PUT http requests respectively. These operations require successful authentication and sufficient permissions. LAVA utilizes Token authentication using http request header. Example:

$ curl -H "Authorization: Token xxxxxx"

Same token is used for REST API and XML-RPC API authentication.

#### Submitting a test job[¶](#submitting-a-test-job "Permalink to this headline")

Sending a POST request on a /jobs/ endpoint will result in attempted job submission in LAVA. There is only one argument which needs to be passed in the request and that is `definition`. Example:

$ curl -H "Authorization: Token xxxxxx" -d '{"definition": "your-testjob-definition-here"}' -H "Content-Type: application/json" -X POST "https://your.lava.hostname/api/v0.2/jobs/"

Other database object can be created in a similar way. Different objects require different fields.

### Deprecated semi-REST API for retrieving results[¶](#deprecated-semi-rest-api-for-retrieving-results "Permalink to this headline")

LAVA makes the test results available directly from the instance, without needing to go through `lavacli`. The results for any test job which the user can view can be downloaded in CSV or YAML format.

For example, the results for test job number 123 are available in CSV format using: `https://validation.linaro.org/results/123/csv`. The same results for job number 123 are available in YAML format using: `https://validation.linaro.org/results/123/yaml`

If you know the test definition name, you can also download the results for that specific test definition only in a similar way: `https://validation.linaro.org/results/123/0_singlenode-advanced/csv` for the data in CSV format and `https://validation.linaro.org/results/123/0_singlenode-advanced/yaml` for the YAML format.

Test definition names use a prefix to show the sequence within the test job, for each namespace. The list of test definitions within a test job can be retrieved using the Summary: `https://validation.linaro.org/results/123/yaml_summary`

Some test jobs can be restricted to particular users or groups of users. The results of these test jobs will be restricted in the same way. To download these results, you will need to specify your username and one of your [Authentication Tokens](first_steps.html#authentication-tokens) when using the REST API. Remember to quote the URL if using it on the command line, to avoid the & character being mis-interpreted by your shell, for example:

$ curl 'https://validation.linaro.org/results/123/0\_singlenode-advanced/yaml?user=user.name&token=yourtokentextgoeshereononeverylongline'

Use the **Username** as specified in [your Profile](/me) - this may differ from the username you use if logging in via LDAP.

Caution

Take care of your tokens - avoid using personal tokens in scripts and test definitions, or any other files that end up in public git repositories. Wherever supported, use `https://` when using a token to avoid it being sent in plain-text.

### Chunking test suite results[¶](#chunking-test-suite-results "Permalink to this headline")

When jobs have a large number of test results in a particular test suite, it is advisable to use test case **chunking**, to provide pagination for downloading test cases via the REST API.

Two special query string arguments are supported for allowing users to **chunk** the test cases when downloading test suite results.

*   **Limit** - determines how many results to read in this chunk
*   **offset** - the number of results already received

Limit and offset are supported only for test suite exports (both csv and yaml). Example:

$ curl 'https://validation.linaro.org/results/123/0\_singlenode-advanced/yaml?limit=100&offset=200'

$ curl 'https://validation.linaro.org/results/123/0\_singlenode-advanced/yaml?user=user.name&token=yourtokentextgoeshereononeverylongline&limit=100&offset=200'

To retrieve the full count of testcases in a single test suite (useful for pagination), you can use the testcase-count REST API method, like so:

$ curl 'https://validation.linaro.org/results/123/0\_singlenode-advanced/+testcase-count?user=user.name&token=yourtokentextgoeshereononeverylongline'

Note

Test cases will be ordered by ID regardless of whether pagination is used or not. This applies to downloading test cases for a particular test suite only.

XML-RPC[¶](#xml-rpc "Permalink to this headline")
-------------------------------------------------

Lots of [methods](../../api/help) are available to query various information in LAVA.

Warning

When using XML-RPC to communicate with a remote server, check whether `https://` can be used to protect the token. `http://` connections to a remote XML-RPC server will transmit the token in plain-text. Not all servers have `https://` configured. If a token becomes compromised, log in to that LAVA instance and delete the token before creating a new one.

The general structure of an XML-RPC call can be shown in this python snippet:

\# Python3
import xmlrpc.client
import simplejson

config \= simplejson.dumps({ ... })
server\=xmlrpc.client.ServerProxy("http://username:API-Key@localhost:8001/RPC2/")
jobid\=server.scheduler.submit\_job(config)

XML-RPC can also be used to query data anonymously:

\# Python3
import xmlrpc.client

server \= xmlrpc.client.ServerProxy("http://sylvester.codehelp/RPC2")
print server.system.listMethods()

Individual XML-RPC commands are documented on the [API Help](../../../api/help) page.

User specified notifications[¶](#user-specified-notifications "Permalink to this headline")
-------------------------------------------------------------------------------------------

Users can request notifications about submitted test jobs by adding a notify block to their test job submission.

The basic setup of the notifications in job definitions will have **criteria**, **verbosity**, **recipients** and **compare** blocks.

*   **Criteria** tell the system when the notifications should be sent
*   **Verbosity** tells the system how much detail should be included in the notification
*   **Recipients** tells the system where to send the notification, and how
*   **Compare** is an optional block that allows the user to request comparisons between results in this test and results from previous test

Here is an example notification setup. For more detailed information see [User notifications in LAVA](user-notifications.html#notifications).

### Example test job notification[¶](#example-test-job-notification "Permalink to this headline")

notify:
  criteria:
    status: incomplete
  verbosity: quiet
  recipients:
  \- to:
     user: neil.williams
     method: irc

Event notifications[¶](#event-notifications "Permalink to this headline")
-------------------------------------------------------------------------

Event notifications are handled by the `lava-publisher` service on the master. By default, event notifications are disabled.

Note

`lava-publisher` is distinct from the [publishing API](publishing-artifacts.html#publishing-artifacts). Publishing **events** covers status changes for devices and test jobs. The publishing API covers copying **files** from test jobs to external sites.

[http://ivoire.dinauz.org/linaro/bus/](http://ivoire.dinauz.org/linaro/bus/) is the home of `ReactOWeb`. It shows an example of the status change information which can be made available using `lava-publisher`. Events include:

*   metadata on the instance which was the source of the event; and
*   description of a status change on that instance.

Event notifications are disabled by default and **must** be configured before being enabled.

See also

[Configuring event notifications](advanced-installation.html#configuring-event-notifications)

### Example metadata[¶](#example-metadata "Permalink to this headline")

*   Date and time
*   Topic (for example `org.linaro.validation.staging.device`)
*   Message UUID
*   Username

The `topic` field is configurable by lab administrators. Its intended use is to allow receivers of events to filter incoming events.

### Event notification types[¶](#event-notification-types "Permalink to this headline")

*   [Device event](#example-device-event) notifications are emitted automatically when a device changes state (e.g. Idle to Running) or health (e.g. Bad to Unknown). Some events are related to testjobs, some are due to admin action.
*   [Testjob event](#example-testjob-event) notifications are emitted automatically when a testjob changes state (e.g. Submitted to Running).
*   [System event](#example-log-event) notifications are emitted automatically when workers change state.
*   [Test Shell event](#example-testshell-event) notifications are emitted only when requested within a Lava Test Shell by a test writer and contain a customized message.

### Example device notification[¶](#example-device-notification "Permalink to this headline")

{
   "device": "staging-qemu05",
   "device\_type": "qemu",
   "health\_status": "Pass",
   "job": 156223,
   "pipeline": true,
   "status": "Idle"
}

### Example testjob notification[¶](#example-testjob-notification "Permalink to this headline")

{
    'health\_check': False,
    'description': 'QEMU pipeline, first job',
    'state': 'Scheduled',
    'visibility': 'Publicly visible',
    'priority': 50,
    'submitter': 'default',
    'job': 'http://calvin.codehelp/scheduler/1995',
    'health': 'Unknown',
    'device\_type': 'qemu',
    'submit\_time': '2018-05-17T11:49:56.336847+00:00',
    'device': 'qemu01'
}

### Example log event notification[¶](#example-log-event-notification "Permalink to this headline")

2018\-05\-17T12:12:15.238331 .codehelp.calvin.worker lavaserver \- \[worker01\] state\=Online health\=Active

### Example test event notification[¶](#example-test-event-notification "Permalink to this headline")

Test writers can cause event notifications to be emitted under the control of a Lava Test Shell. This example uses an inline test definition.

    \- repository:
        metadata:
          format: Lava-Test Test Definition 1.0
          name: apache-server
          description: "test events"
          os:
          \- debian
          scope:
          \- functional
        run:
          steps:
          \- lava-test-event demonstration
      from: inline
      name: test-event
      path: inline/test-event.yaml

2018\-05\-17T11:51:22.542416 org.linaro.validation.event lavaserver \- {"message": "demonstration", "job": "1995"}

### Write your own event notification client[¶](#write-your-own-event-notification-client "Permalink to this headline")

It is quite straightforward to communicate with `lava-publisher` to listen for events. This example code shows how to connect and subscribe to `lava-publisher` job events. It includes a simple main function to run on the command line if you wish:

python zmq\_client.py -j 357 --hostname tcp://127.0.0.1:5500 -t 1200

zmq\_client.py script:

import sys
import ssl
import argparse
import yaml
import signal
import zmq
import xmlrpc.client
from urllib.parse import urlsplit

FINISHED\_JOB\_STATUS \= \["Complete", "Incomplete", "Canceled"\]

class JobEndTimeoutError(Exception):
    """ Raise when the specified job does not finish in certain timeframe. """

class Timeout:
    """ Timeout error class with ALARM signal. Accepts time in seconds. """

    class TimeoutError(Exception):
        pass

    def \_\_init\_\_(self, sec\=0):
        self.sec \= sec

    def \_\_enter\_\_(self):
        signal.signal(signal.SIGALRM, self.timeout\_raise)
        if not self.sec:
            self.sec \= 0
        signal.alarm(self.sec)

    def \_\_exit\_\_(self, \*args):
        signal.alarm(0)

    def timeout\_raise(self, \*args):
        raise Timeout.TimeoutError()

class JobListener:
    def \_\_init\_\_(self, url):
        self.context \= zmq.Context.instance()
        self.sock \= self.context.socket(zmq.SUB)

        self.sock.setsockopt(zmq.SUBSCRIBE, b"")
        self.sock.connect(url)

    def wait\_for\_job\_end(self, job\_id, timeout\=None):

        try:
            with Timeout(timeout):
                while True:
                    msg \= self.sock.recv\_multipart()
                    try:
                        (topic, uuid, dt, username, data) \= msg\[:\]
                    except IndexError:
                        \# Dropping invalid message
                        continue

                    data \= yaml.safe\_load(data)
                    if "job" in data:
                        if data\["job"\] \== job\_id:
                            if data\["health"\] in FINISHED\_JOB\_STATUS:
                                return data

        except Timeout.TimeoutError:
            raise JobEndTimeoutError(
                "JobListener timed out after %s seconds." % timeout
            )

def lookup\_publisher(hostname, https):
    """
 Lookup the publisher details using XML-RPC
 on the specified hostname.
 """
    xmlrpc\_url \= "http://%s/RPC2" % (hostname)
    if https:
        xmlrpc\_url \= "https://%s/RPC2" % (hostname)
    server \= xmlrpc.client.ServerProxy(xmlrpc\_url)
    try:
        socket \= server.scheduler.get\_publisher\_event\_socket()
    except ssl.SSLError as exc:
        sys.stderr.write("ERROR %s\\n" % exc)
        return None
    port \= urlsplit(socket).port
    listener\_url \= "tcp://%s:%s" % (hostname, port)
    print("Using %s" % listener\_url)
    return listener\_url

def main():
    """
 Parse the command line
 For simplicity, this script does not handle usernames
 and tokens so needs a job ID. For support submitting
 a test job as well as watching the events, use lavacli.
 """
    parser \= argparse.ArgumentParser()
    parser.add\_argument("-j", "--job-id", type\=int, help\="Job ID to wait for")

    parser.add\_argument(
        "--https", action\="store\_true", help\="Use https:// for this hostname"
    )

    parser.add\_argument("-t", "--timeout", type\=int, help\="Timeout in seconds")
    parser.add\_argument("--hostname", required\=True, help\="hostname of the instance")

    options \= parser.parse\_args()

    try:
        publisher \= lookup\_publisher(options.hostname, options.https)
    except xmlrpc.client.ProtocolError as exc:
        sys.stderr.write("ERROR %s\\n" % exc)
        return 1

    if not publisher:
        return 1

    if options.job\_id:
        listener \= JobListener(publisher)
        print(listener.wait\_for\_job\_end(options.job\_id, options.timeout))
    print("\\n")
    return 0

if \_\_name\_\_ \== "\_\_main\_\_":
    main()

Download or view the complete example: [examples/source/zmq\_client.py](examples/source/zmq_client.py)

If you are interested in using event notifications for a custom [frontend](glossary.html#term-frontend), you may want also to look at the code for the ReactOWeb example website: [https://github.com/ivoire/ReactOWeb](https://github.com/ivoire/ReactOWeb)

### Submit a job and wait on notifications[¶](#submit-a-job-and-wait-on-notifications "Permalink to this headline")

A common request from LAVA users is the ability to submit a test job, wait for the job to start and then monitor it directly as it runs. Recent versions of [lavacli](lavacli.html#lavacli) support this directly.