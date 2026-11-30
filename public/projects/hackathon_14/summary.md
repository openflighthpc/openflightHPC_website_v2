# Hackathon 14

The goal was to explore the Lustre file system, setting up our own distributed file system on virtual machines and then developing tools to make Lustre easier to use and understand for administrators and users.

# What was done

Six projects were completed around the theme:

- **Lustre Library Education Tool:** An interactive website explaining how Lustre works using a library analogy.
- **Middle Man CLI:** A CLI that links commands together and cleans up their output, making it easier to read.
- **Hosting Lustre in Docker:** A distributed Lustre setup across privileged Docker containers sharing a VM kernel.
- **Quota Management:** Research into a CLI tool for visualising and predicting Lustre quota usage.
- **Lustre Stripe Tool:** A Next.js application showing how files are striped across OSTs, with recommendations for better balance.
- **Documentation & Test Environment:** A pinned Lustre test environment used to verify an upstream documentation change submitted to the Lustre manual.

# What was learnt

We learnt how Lustre's architecture separates metadata from file contents and distributes storage across servers, why that matters in HPC environments, and that presenting results through a clear interface rather than raw command output makes distributed storage far more approachable. We also saw the value of a pinned, reproducible test environment when verifying real Lustre behaviour and contributing documentation changes upstream.
