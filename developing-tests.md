https://docs.lavasoftware.org/lava/developing-tests.html 

Writing Tests[¶](#writing-tests "Permalink to this headline")
=============================================================

The LAVA dispatcher currently supports tests being run in a number of ways:

*   [Lava-Test Test Definition 1.0](writing-tests.html#writing-tests-1-0) (POSIX shell based testing) using an overlay.
    *   lava-test-case handling
    *   MultiNode support
    *   inline test definitions
    *   regular expression pattern matching
*   [LAVA Test Monitor](monitors.html#writing-tests-monitor) (simple pass/fail pattern matching)
*   [Interactive](interactive.html#writing-tests-interactive) (direct control over the test device)

The most common style of test currently in use is the `Lava-Test Test Definition 1.0` using `lava-test-case`. During the deploy action, an overlay is added to the [DUT](glossary.html#term-dut) filesystem including the test writer commands and LAVA helper scripts. The test action uses a helper script to execute the test writer commands and other helper scripts are used to report test results back to the dispatcher, wrapping results in special marker text to allow for easy identification. The dispatcher parses out those test results and reports them alongside the test job log output. Test Shell Definitions contain individual inline commands or references to repositories to deploy custom scripts using a variety of programming languages, according to the support available on the DUT.

Introduction to the LAVA Test Developer Guide[¶](#introduction-to-the-lava-test-developer-guide "Permalink to this headline")
-----------------------------------------------------------------------------------------------------------------------------

This guide aims to enable users to be able to

1.  Submit desired jobs/tests on targets deployed where the LAVA server is located and report results.
2.  Understand how test job files need to be written so that jobs get submitted properly.
3.  Understand the options for running the test operation. No one test method can suit all test operations or all devices.
4.  Understand how test shell definitions need to be written, depending on how the test should be executed.

Pay particular attention to sections on:

*   [Writing a LAVA job submission](pipeline-writer.html#writing-pipeline-submission)
*   [Writing commands to run on the device](writing-tests.html#writing-test-commands)
*   [Writing custom scripts to support tests](writing-tests.html#custom-scripts)
*   [Best practices for writing a LAVA test job](writing-tests.html#best-practices)

### Guide Contents[¶](#guide-contents "Permalink to this headline")

*   [Dispatcher Action Reference](dispatcher-actions.html#dispatcher-actions)
*   [Lava-Test Test Definition 1.0](lava_test_shell.html#lava-test-shell)
*   [Write portable test definitions](writing-tests.html#test-definition-portability)
*   [Writing a monitors test action](monitors.html#writing-tests-monitor)
*   [Writing an interactive test action](interactive.html#writing-tests-interactive)

### Assumptions at the start of this guide[¶](#assumptions-at-the-start-of-this-guide "Permalink to this headline")

1.  The desired board is already configured for use with a LAVA Server instance.
2.  A user account (username, password, email address) is already created by a LAVA administrator on your behalf, with permissions to submit jobs.
3.  `lavacli` is already installed on your test system and a suitable authentication token has been added.
4.  You are familiar with submitting jobs written by someone else, including viewing the logs file for a job, viewing the definition used for that job and accessing the complete log.

To install `lavacli`, see [lavacli](lavacli.html#lavacli).

To authenticate `lavacli`, see [Authentication Tokens](first_steps.html#authentication-tokens).

To find out more about submitting tests written by someone else, see [Submitting your first job](first-job.html#submit-first-job).

To find out more about viewing job details, see [Job Submission](first-job.html#job-submission).

Checking device availability[¶](#checking-device-availability "Permalink to this headline")
-------------------------------------------------------------------------------------------

Use the LAVA scheduler to view the device types and devices available in your LAVA instance. The main scheduler status page shows data for each [device type](glossary.html#term-device-type) as well as the currently active jobs. Also check the Devices pages:

*   All Devices - includes retired devices to which jobs cannot be submitted.
*   All Active Devices - lists only devices to which jobs can be submitted
*   All Devices Health - limited to just the latest health status of each device.
*   My Devices - available from your profile menu by clicking on your name once signed into the instance.

For a [MultiNode](writing-multinode.html#writing-multinode) job, you may need to check more than one [device type](glossary.html#term-device-type).

LAVA looks at the [device health](lava-scheduler-device-help.html#device-status) when working out if a particular device is available for a new job:

*   Good, Unknown - jobs can be submitted OK.
*   Restricted - only specific users may submit jobs.
*   Retired - this device is not available; jobs will be rejected if all devices of this type are retired.

Finding an image to run on the device[¶](#finding-an-image-to-run-on-the-device "Permalink to this headline")
-------------------------------------------------------------------------------------------------------------

Typically, the easiest thing to do here is to start with an image which is already in use in LAVA. You can find one of these images by checking the [device type](glossary.html#term-device-type) in LAVA and viewing some of the jobs for devices of this type from the table on that page. e.g. for QEMU devices on validation.linaro.org:

[https://validation.linaro.org/scheduler/device\_type/qemu](https://validation.linaro.org/scheduler/device_type/qemu)

Actions to be run for a LAVA test[¶](#actions-to-be-run-for-a-lava-test "Permalink to this headline")
-----------------------------------------------------------------------------------------------------

There are three important sets of actions that will normally be run for a LAVA test:

1.  **Deploy**: The actions needed to set up a device to boot a test image. Each device type may support a range of different deployment methods.
2.  **Boot**: The steps to follow to start the test image on the device. Each device type may support a range of different boot methods.
3.  **Test**: Run the lava test definition, running the specified tests. All methods use the `test` action. Syntax varies according to the method chosen.

Example of Lava Test[¶](#example-of-lava-test "Permalink to this headline")
---------------------------------------------------------------------------

This example will use syntax for the Lava-Test Test Definition 1.0 as well as covering device tags and checksums which may be useful for all test jobs.

### Deploying a pre-built QEMU image[¶](#deploying-a-pre-built-qemu-image "Permalink to this headline")

actions:
  \- deploy:
      timeout:
        minutes: 5
      to: tmpfs
      images:
          rootfs:
            image\_arg: \-drive format=raw,file={rootfs}
            url: https://files.lavasoftware.org/components/lava/standard/debian/stretch/amd64/2/stretch.img.gz
            compression: gz

### Using device tags[¶](#using-device-tags "Permalink to this headline")

A [device tag](glossary.html#term-device-tag) marks a specified device as having specific hardware capabilities which other devices of the same [device type](glossary.html#term-device-type) may not. To test these capabilities, a test job can specify a list of tags which the device **must** support. If no devices exist which match all of the required tags, the job submission will fail. If devices support a wider range of tags than required in the test job (or the test job requires no tags), any of those devices can be used for the test job.

Note

Test jobs which use [device tag](glossary.html#term-device-tag) support can **only** be submitted to instances which have those tags defined **and** assigned to the requested boards. In your LAVA instance, check the device information to see what tags are used.

When writing a normal single-node test job, the desired tags should be listed as a top level list of strings in the job definition, i.e. at the same level as `job_name`, `timeouts`, `metadata` and `device_type`:

\# Your first LAVA JOB definition for an x86\_64 QEMU
device\_type: qemu
job\_name: QEMU pipeline, first job

tags:
\- tap\_device
\- virtual\_io

timeouts:
  job:
    minutes: 15
  action:
    minutes: 5
priority: medium
visibility: public

\# context allows specific values to be overridden or included
context:
  \# tell the qemu template which architecture is being tested
  \# the template uses that to ensure that qemu-system-x86\_64 is executed.
  arch: amd64

metadata:
  \# please change these fields when modifying this job for your own tests.
  docs-source: first-job
  docs-filename: qemu-pipeline-first-job.yaml

For [MultiNode](glossary.html#term-multinode) test jobs, the tags are defined as part of the MultiNode protocol block:

protocols:
  lava-multinode:
    roles:
      client:
        device\_type: qemu
        context:
          arch: amd64
        count: 1
        \# In this example, only one role in the group uses tags
        tags:
        \- tap\_device
        \- virtual\_io
      server:
        device\_type: qemu
        context:
          arch: amd64
        count: 1
    timeout:
      seconds: 60

Device tags are only relevant during scheduling of the test job and have no meaning to the dispatcher once the job is running.

### Using checksums[¶](#using-checksums "Permalink to this headline")

If an MD5 or SHA256 checksum is provided alongside the URL of the file to be used in a test job, the downloaded content will be checked against the provided checksum. The test job will fail as `Incomplete` if the checksum fails to match.

Avoid using URLs which include shortcuts like `latest` when providing the checksum. Specify the full URL to ensure consistency between tests.

See also

[Make your tests and setup verbose](debugging.html#make-tests-verbose)

### Using Lava-Test Test Definition 1.0[¶](#using-lava-test-test-definition-1-0 "Permalink to this headline")

The `Lava-Test Test Definition 1.0` action provides a way to employ a black-box approach to testing on the target device. Its format is:

\- test:
    failure\_retry: 3
    name: kvm-basic-singlenode
    timeout:
      minutes: 5
    definitions:
        \- repository:
            metadata:
                format: Lava-Test Test Definition 1.0
                name: smoke-tests-basic
                description: "Basic system test command for Linaro Ubuntu images"
            run:
                steps:
                    \- printenv
          from: inline
          name: env-dut-inline
          path: inline/env-dut.yaml
        \- repository: git://git.linaro.org/lava-team/lava-functional-tests.git
          from: git
          path: lava-test-shell/smoke-tests-basic.yaml
          name: smoke-tests
        \- repository: https://git.linaro.org/lava-team/lava-functional-tests.git
          from: git
          path: lava-test-shell/single-node/singlenode03.yaml
          name: singlenode-advanced

The `definitions` list here may contain multiple test definition URLs. These will all be run sequentially in one run on the test device, and it will not be rebooted between the definitions.

See also

[Dispatcher Actions](actions-test.html#test-action-definitions)

See also

`lava_test_shell` [developer documentation](lava_test_shell.html)