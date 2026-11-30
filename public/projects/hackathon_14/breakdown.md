# Hypothesis

The aim of this hackathon was to explore the Lustre file system: setting up a file system for ourselves on virtual machines with multiple OSTs, then developing tools and helpers to make using and understanding Lustre easier for administrators and users.

# Approach

### Lustre Library Education Tool

The goal behind this tool was to come to terms with what Lustre is doing and why it is used in HPC environments. An analogy of a library proved a helpful way to understand how Lustre operates. A traditional file system is like a library with a single bookshelf that many people want to access at once: the area around it becomes congested and users can be left waiting a long time for the books (data) they need.

![A regular file system illustrated as one library bookshelf serving many users](extras/regular_fs_library.webp)

In an HPC environment with many users this approach does not scale. If instead the library had multiple bookshelves and a desk of librarians directing each user to where their book can be found, congestion would be drastically reduced and the time to retrieve a requested book would be much shorter. Lustre essentially works in this way: it separates metadata from file contents and distributes storage across several servers. A simulation was prototyped to demonstrate this analogy.

![The Lustre file system illustrated as a library with multiple bookshelves and librarians](extras/lustre_library.webp)

The website allows users to click the different components, and each click explains that component's representation and purpose within the system.

### Middle Man CLI

A CLI was built using [oclif](https://oclif.io) to link common commands together and then clean up their output, making it easier for the end user to read. An example of how this tool could be used is showing more information about the mounted targets and how much storage is being provided.

### Hosting Lustre in Docker

The goal was to use Docker to host a distributed storage network. Because Lustre runs as a kernel module, a VM was used to supply the kernel that Lustre requires, with privileged Docker containers sharing that kernel. Four additional disks were attached to the VM, and a Docker container was created to manage each one, with each disk passed through as a device. One container was designated the management node (MGS), one handled metadata (MDS) and the remaining two provided storage (OSS). A client node was then created to access the Lustre storage, successfully completing the setup.

A single shared Dockerfile was created for all of the Lustre nodes, installing all of the required packages and setting up the URL from which the RPMs are pulled.

A setup script was created for each node, configuring the Lustre network (LNet) and mounting all of the drives to make them accessible.

### Quota Management

Research was performed into a quota management system for Lustre that would work as a CLI tool, allowing for visualisation and prediction of existing quota usage. The longer-term plan is to turn this research into a single administration tool that ensures disk usage is maintained fairly across all users.

### Lustre Stripe Tool

An application was built using [Next.js](https://nextjs.org) to show how files are structured across OSTs and to provide recommendations for better balancing them. The main goal was to provide a better user interface than the built-in commands for viewing this information.

The tool scans a directory tree and reports where each file is stored:

![The stripe tool scanning folders](extras/Stripe_img1.webp)

Storage usage can then be compared across the cluster's OSTs:

![The stripe tool showing storage balance across OSTs](extras/Stripe_img2.webp)

The placement of files onto individual OSTs can be explored as a map:

![The stripe tool visualising files mapped onto OSTs](extras/Stripe_img3.webp)

Finally, the tool offers advice on how the layout could be improved:

![The stripe tool advising how striping could be improved](extras/Stripe_img4.webp)

### Lustre Documentation & Lustre Test Environment

First, a Lustre test environment was set up. Pre-hackathon time was used to prepare a script for producing a small VM-based Lustre system, with everything correctly pinned, allowing an install and setup to be run through quickly during the event.

![Lustre test environment diagram](extras/Lustre_Diagram.webp)

The secondary goal was familiarisation with the upstream documentation update process. An issue was chosen that required running commands to address: [LUDOC-364](https://jira.whamcloud.com/browse/LUDOC-364) was selected because the new command behaviour could be verified against the test environment. Once the docxml was updated in line with the [Writing Guidelines](https://wiki.lustre.org/Lustre_Manual_Changes#Writing_Guidelines), the changes were submitted.

![The documentation changes being pushed for review](extras/Documentation_push.webp)

# What was learnt

Building the tools required a working understanding of Lustre's architecture and how it differs from traditional file systems. Rather than treating Lustre as a black box, the hackathon began by pinning down what each component is responsible for and how they fit together, understanding that went on to underpin every tool that followed.

The striping tool provided a reminder that what users care about is not the plumbing but the answers: which files are where, whether storage is balanced, and what to do about it. Wrapping this in a clear interface proved far more approachable than leaving users to interpret raw command output. This was echoed in the Middle Man CLI, where reformatting command output made it much easier to digest.

Contributing to the Lustre documentation showed how valuable a trusted test environment is. Being able to run and verify command behaviour against a real, small Lustre system meant the documentation change could be checked against reality rather than guesswork, and pinning the environment into a reusable script meant it could be stood up again quickly.

## Links

[github](https://github.com/openflighthpc/Hackathon-14/tree/main)
