https://docs.lavasoftware.org/lava/dispatcher-format.html

Writing YAML job submission files[¶](#writing-yaml-job-submission-files "Permalink to this headline")
=====================================================================================================

[Online YAML](http://yaml-online-parser.appspot.com/) Parser.

The submission format schema has not been created, so the detail may change and errors in the content might not be picked up by the code, so take care when preparing new files.

Basics of the YAML format[¶](#basics-of-the-yaml-format "Permalink to this headline")
-------------------------------------------------------------------------------------

### Basic structure for job submission[¶](#basic-structure-for-job-submission "Permalink to this headline")

The basic structure of the submission YAML is:

1.  parameters for the job
2.  list of actions.

The parameters for a job **must include**:

1.  a `device_type`
2.  a `job_name`

Other parameters commonly supported include:

1.  `job_timeout` - the default for this is not currently decided, so always specify a timeout for the job as a whole.
2.  `action_timeout` - the default timeout for each individual action within the job, unless an explicit timeout is set later in the YAML.
3.  `priority`

See also

[Timeouts](timeouts.html#timeouts)

device\_type: kvm
job\_name: kvm-pipeline
job\_timeout:
  minutes: 15            # timeout for the whole job (default: ??h)
action\_timeout:
  minutes: 5         # default timeout applied for each action; can be overridden in the action itself (default: ?h)
priority: medium

In YAML, a list has a name, then a colon then an indented set of items, each of which is preceded by a hyphen:

actions:
   \- deploy:

Within a single action, like `deploy`, the parameters for that action are expressed as a hash (or dict in python terminology). In YAML, this is presented as an indented block of lines **without** a preceding hyphen.

actions:
   \- deploy:
       timeout:
         minutes: 20
       to: tmpfs
       images:
         rootfs:
           url: https://images.validation.linaro.org/kvm/standard/stretch-2.img.gz
           image\_arg: \-drive format=raw,file={rootfs}
           compression: gz

This stanza describes a deployment strategy where the timeout for the entire deployment action is 20 minutes, the deployment happens to `tmpfs` (it is up to the python code for the strategy to work out what this means or fail the validation of the pipeline). The deployment uses an `image` and the deployment data to be used is that for a Debian system.

As the refactoring proceeds, other media can be supported in the `to` instruction and other deployment types can be supported apart from `image`. The final schema will need to express the available values for deployment strategies, boot strategies and test strategies. A new strategy will need support in the [Basic structure for device\_type configuration](#yaml-device-type) for each type which supports that strategy and in the python code to implement a pipeline for that strategy.

The rest of the actions are listed in the same way - the name of the top level Strategy Action class as a list item, the parameters for that action class as a dictionary.

Individual actions and parameters are described under [Dispatcher Action Reference](dispatcher-actions.html#dispatcher-actions).

### Sample JOB definition for a KVM[¶](#sample-job-definition-for-a-kvm "Permalink to this headline")

device\_type: kvm

job\_name: kvm-pipeline
job\_timeout:
  minutes: 15            # timeout for the whole job (default: ??h)
action\_timeout:
  minutes: 5         # default timeout applied for each action; can be overridden in the action itself (default: ?h)
priority: medium

actions:

   \- deploy:
       timeout:
         minutes: 20
       to: tmpfs
       images:
         rootfs:
           url: https://images.validation.linaro.org/kvm/standard/stretch-2.img.gz
           image\_arg: \-drive format=raw,file={rootfs}
           compression: gz

   \- boot:
       method: kvm
       media: tmpfs
       failure\_retry: 2
       prompts:
         \- 'linaro-test'
         \- 'root@debian:~#'

   \- test:
       failure\_retry: 3
       name: kvm-basic-singlenode  \# is not present, use "test $N"
       timeout:
         minutes: 5 \# uses install:deps, so takes longer than singlenode01
       definitions:
           \- repository: git://git.linaro.org/lava-team/lava-functional-tests.git
             from: git
             path: lava-test-shell/smoke-tests-basic.yaml
             name: smoke-tests
           \- repository: https://git.linaro.org/lava-team/lava-functional-tests.git
             from: git
             path: lava-test-shell/single-node/singlenode03.yaml
             name: singlenode-advanced

To see an example of how the sample YAML would look as a python snippet, use the [Online YAML](http://yaml-online-parser.appspot.com/) Parser.

### Basic structure for device\_type configuration[¶](#basic-structure-for-device-type-configuration "Permalink to this headline")

To take advantage of the new dispatcher design and to make the LAVA device configuration more consistent, a new format is being created for the device\_type and device configuration files, again using YAML.

The device type outlines which strategies devices of this type are able to support. The parameters and commands contained in the device\_type configuration will apply to all devices of this type.

The main block is a dictionary of actions. Each item is the name of the strategy containing a list of arguments. All strategies require a `method` of how that strategy can be implemented. The methods supported by this device type appear as a list.

actions:
 deploy:
   \# list of deployment methods which this device supports
   methods:
     \- image
   \# no need for root-part, the MountAction will need to sort that out.

 boot:
   prompts:
     \- 'linaro-test'
     \- 'root@debian:~#'
   \# list of boot methods which this device supports.
   methods:
     \- qemu
   \# Action specific stanza
   command:
     \# allows for the one type to support different binaries
     amd64:
       qemu\_binary: qemu-system-x86\_64
   \# only overrides can be overridden in the Job
   overrides:
     \- boot\_cmds
     \- qemu\_options
   parameters:
     boot\_cmds:
       \- root: /dev/sda1
       \- console: ttyS0,115200
     qemu\_options:
       \- \-nographic
     machine:
        accel=kvm:tcg
     net:
       \- nic,model=virtio
       \- user

### Basic structure for device configuration[¶](#basic-structure-for-device-configuration "Permalink to this headline")

Individual devices then populate parameters for a specified device\_type.

root\_part: 1
architecture: amd64
memory: 512

### Overriding values in device type, device dictionary and the job context[¶](#overriding-values-in-device-type-device-dictionary-and-the-job-context "Permalink to this headline")

Administrators have full control over which values allow overrides, in the following sequence:

1.  the [device dictionary](glossary.html#term-device-dictionary) can always override variables in the device-type template by setting the variable name to a new value.
2.  the job definition **can** override the device dictionary if the device dictionary has no value set for that variable.
3.  job definition can be **allowed** to override a variable from the device dictionary **only** if the device type template specifically allows this by allowing a variable from the job context to override a variable from the device dictionary **and only** if the variable name in the job context differs from the name used in the device dictionary.
4.  Variables which should never be overridden can be included as simple text in the device type template **or** always defined in the device dictionary for all devices of that type. Remember to [Only protect the essential components](review-criteria.html#essential-components).

Where there is no sane default available for a device type template, the validation of the pipeline **must** invalidate a job submission which results in a missing value.

Currently, these override rules are not clearly visible from the UI, this will change as development continues.

Device type templates exist as files in `/etc/lava-server/dispatcher-config/device-types` and can be modified by the local administrators without losing changes when the packages are updated.

Device dictionaries exist in the database of the instance and can be modified from the command line on the server - typically this will require `sudo`. See [Developer access to django shell](development.html#developer-access-to-django-shell).

#### Example One[¶](#example-one "Permalink to this headline")

For a device dictionary containing:

{% set console\_device: '/dev/ttyO0' %}

The job is unable to set an override using the same variable name, so this will fail to set `/dev/ttyAMX0`:

context:
  console\_device: /dev/ttyAMX0

The final device configuration for that job will use `/dev/ttyO0`.

#### Example Two[¶](#example-two "Permalink to this headline")

If the device dictionary contains no setting for `console_device`, then the job context value can override the device type template default:

context:
  console\_device: /dev/ttyAMX0

The final device configuration for that job will use `/dev/ttyAMX0`.

#### Example Three[¶](#example-three "Permalink to this headline")

If the device type template supports a specific job context variable, the job can override the device dictionary. If the device type template contains:

{% set mac\_address \= tftp\_mac\_address | default(mac\_address) %}

The device dictionary can set:

{% set mac\_address: '00:01:73:69:5A:EF' %}

If the job context sets:

context:
  tftp\_mac\_address: 'FF:01:00:69:AA:CC'

Then the final device configuration for that job will use:

'TFTP on MAC Address: FF:01:00:69:AA:CC'

If the job context does not define `tftp_mac_address`, the final device configuration for that job will use:

'TFTP on MAC Address: 00:01:73:69:5A:EF'

This mechanism holds for variables set by the base template as well:

{% set base\_kernel\_args \= extra\_kernel\_args | default(base\_kernel\_args) %}

### Provide environment variables for the device in the job description[¶](#provide-environment-variables-for-the-device-in-the-job-description "Permalink to this headline")

The job can define environment variables for the device:

environment:
  FOO: bar
  BAR: baz

The variables are available in the test shell environment and can be referenced in test scripts then.

For multinode jobs, the environment has to be defined for each multinode role separately:

protocols:
  lava-multinode:
    roles:
      node\_a:
        environment:
          FOO: bar
      node\_b:
        environment:
          BAR: baz

Environment variables defined in the job will override environment variables of the same name defined in the device dictionary. See [Exported parameters](lava-scheduler-device-dictionary.html#device-dictionary-exported-parameters).

### Pipeline Device Configuration[¶](#pipeline-device-configuration "Permalink to this headline")

Device configuration is a combination of the [device dictionary](glossary.html#term-device-dictionary) and the [device type](glossary.html#term-device-type) template. A sample [device dictionary](glossary.html#term-device-dictionary) (jinja2 child template syntax) for nexus 10 will look like the following:

{% extends 'nexus10.jinja2' %}
{% set adb\_serial\_number \= 'R32D300FRYP' %}
{% set fastboot\_serial\_number \= 'R32D300FRYP' %}
{% set fastboot\_options \= \['-u'\] %}
{% set device\_info \= \[{'board\_id': 'R32D300FRYP'}\] %}
{% set connection\_command \= 'adb -s R32D300FRYP shell' %}
{% set soft\_reboot\_command \= 'adb -s R32D300FRYP reboot bootloader' %}

The corresponding [device type](glossary.html#term-device-type) template for nexus 10 is as follows:

{% extends 'base.jinja2' %}
{% block body %}
adb\_serial\_number: {{ adb\_serial\_number|default('0000000000') }}
fastboot\_serial\_number: {{ fastboot\_serial\_number|default('0000000000') }}
fastboot\_options: {{ fastboot\_options|default(\[\]) }}
device\_info: \[{'board\_id': 'R32D300FRYP'}\]

{% block vland %}
{\# skip the parameters dict at top level #}
{% endblock %}

actions:
  deploy:
    methods:
      fastboot:
    connections:
      serial:
      adb:
  boot:
    connections:
      adb:
    methods:
      fastboot:

{% endblock %}

The [device type](glossary.html#term-device-type) template extends base.jinja2 which is the base template used by all devices and has logic to replace some of the values provided in the [device dictionary](glossary.html#term-device-dictionary). For example, the following lines within base.yaml will add connection command to the device:

{% if connection\_command %}
commands:
    connect: {{ connection\_command }}
{% endif %}

See ``/etc/lava-server/dispatcher-config/device-types/base.yaml for the complete content of `base.yaml``

The above [device dictionary](glossary.html#term-device-dictionary) and the [device type](glossary.html#term-device-type) template are combined together in order to form the device configuration which will look like the following for a nexus 10 device:

commands:
    connect: adb -s R32D300FRYP shell
    soft\_reboot: adb -s R32D300FRYP reboot bootloader
adb\_serial\_number: R32D300FRYP
fastboot\_serial\_number: R32D300FRYP
fastboot\_options: \['-u'\]
device\_info: \[{'board\_id': 'R32D300FRYP'}\]

actions:
  deploy:
    methods:
      fastboot:
    connections:
      serial:
      adb:
  boot:
    connections:
      adb:
    methods:
      fastboot:

timeouts:
  actions:
    apply-overlay-image:
      seconds: 120
    umount-retry:
      seconds: 45
    lava-test-shell:
      seconds: 30
    power\_off:
      seconds: 5
  connections:
    uboot-retry:
      seconds: 60

Use the following [lavacli](lavacli.html#lavacli) command to get the device configuration in the command line:

lavacli \--uri http://localhost/RPC2 devices dict get \--render qemu01

which will download the device configuration and print it to stdout.

### Viewing the Device Dictionary[¶](#viewing-the-device-dictionary "Permalink to this headline")

#### On scheduler device detail page[¶](#on-scheduler-device-detail-page "Permalink to this headline")

The current [device dictionary](glossary.html#term-device-dictionary) content is available on the scheduler device detail page, under the Configuration property as a link called Device Dictionary, e.g. for a device called `qemu01`, the URL to view this page would be `/scheduler/device/qemu01/`.

#### On Job Description Tab[¶](#on-job-description-tab "Permalink to this headline")

The information from [device dictionary](glossary.html#term-device-dictionary) is also available from the `Job Description` tab of a pipeline device. On the job details page e.g. [https://staging.validation.linaro.org/scheduler/job/136847](https://staging.validation.linaro.org/scheduler/job/136847) click on `Job Description` tab, in which the first section gives information about the device.

#### As Admin[¶](#as-admin "Permalink to this headline")

1.  See [Viewing current device dictionary content](pipeline-admin.html#viewing-device-dictionary-content)
2.  See also [Using XML-RPC](pipeline-admin.html#updating-device-dictionary-using-xmlrpc)

Dispatcher actions[¶](#dispatcher-actions "Permalink to this headline")
-----------------------------------------------------------------------

### Mapping deployment actions to the python code[¶](#mapping-deployment-actions-to-the-python-code "Permalink to this headline")

1.  See also [Following the code flow](dispatcher-design.html#code-flow)
2.  Start at the parser. Ensure that the parser can find the top level Strategy (the `name` in `action_data`).
3.  If a specific strategy class exists and is included in the parser, the Strategy class will be initialized with the current pipeline using the `select` classmethod of the strategy. Only subclasses of the Strategy class will be considered in the selection. The subclasses exist in the actions/ directory in a sub-directory named after the strategy and a python file named after the particular method.
4.  The `accepts` classmethod of the Strategy subclass determines whether this subclass will be used for this job. Subclasses need to be imported into the parser to be considered. (`pylint` will complain, so mark these import lines to disable `unused-import`.)
5.  The initialization of the Strategy subclass instantiates the top-level Action for this Strategy.
6.  The named Action then populates an internal pipeline when the Strategy subclass adds the top-level Action to the job pipeline.
7.  Actions cascade, adding more internal pipelines and more Actions until the Strategy is complete. The Action instantiating the internal pipeline should generally be constrained to just that task as this makes it easier to implement RetryActions and other logical classes.
8.  The parser moves on to the next Strategy.
9.  If the parser has no explicit Strategy support, it will attempt to `find` an Action subclass which matches the requested strategy. This support may be removed once more strategies and Action sub-classes are defined.

### Deployment actions[¶](#deployment-actions "Permalink to this headline")

#### Supported methods[¶](#supported-methods "Permalink to this headline")

1.  **image**
    
    An image deployment involves downloading the image and applying a LAVA overlay to the image using loopback mounts. The LAVA overlay includes scripts to automate the tests and the test definitions supplied to the `test` strategy.
    
    Example code block:
    
    \- deploy:
        timeout:
          minutes: 20
        to: tmpfs
        images:
          rootfs:
            url: https://images.validation.linaro.org/kvm/standard/stretch-2.img.gz
            image\_arg: \-drive format=raw,file={rootfs}
            compression: gz
    

### Boot actions[¶](#boot-actions "Permalink to this headline")

#### Supported methods[¶](#id1 "Permalink to this headline")

1.  **kvm**
    
    The KVM method uses QEMU to boot an image which has been downloaded and had a LAVA overlay applied using an [Image](#image) deployment.
    
    Example code block:
    
    \- boot:
     method: kvm
     media: tmpfs
     failure\_retry: 2
     prompts:
       \- 'linaro-test'
       \- 'root@debian:~#'
    

### Test actions[¶](#test-actions "Permalink to this headline")

Example code block:

\- test:
    failure\_retry: 3
    name: kvm-basic-singlenode  \# is not present, use "test $N"
    \# only s, m & h are supported.
    timeout:
      minutes: 5 \# uses install:deps, so takes longer than singlenode01
    definitions:
        \- repository: git://git.linaro.org/lava-team/lava-functional-tests.git
          from: git
          path: lava-test-shell/smoke-tests-basic.yaml
          name: smoke-tests
        \- repository: https://git.linaro.org/lava-team/lava-functional-tests.git
          from: git
          path: lava-test-shell/single-node/singlenode03.yaml
          name: singlenode-advanced

### Metadata[¶](#metadata "Permalink to this headline")

This is an optional parameter that can be added to any YAML job definition. It takes a list of `key: value` arguments which can be used later to query the test results and find similar jobs (incoming features).

Example:

metadata:
    foo: bar
    bar: foo

### Submit actions[¶](#submit-actions "Permalink to this headline")

There is no submit action in the pipeline. Results are transmitted live from any class in the pipeline with support for declaring a result.

There is no meta-format for the results, results are based on the test job and do not exist without reference to the test job.