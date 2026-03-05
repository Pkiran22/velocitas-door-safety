# Getting Started

## Prerequisites

1. For this blueprint, an **Ubuntu Cloud image** is used on QEMU. Theoretically, any other Linux image should also work, but this has not been tested.

2. Ensure that you have a proper internet connection and the following tools installed before starting the operation. Refer to the documentation links if needed.

### Required Tools

- **Ubuntu in QEMU**
  - https://ubuntu.com/server/docs/how-to/virtualisation/qemu/
  - https://documentation.ubuntu.com/public-images/public-images-how-to/launch-qcow-with-qemu/

- **Docker**
  - https://docs.docker.com/engine/install/ubuntu/

- **Git**
  - https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

---

# Demo Steps

## Hosting digital.auto Runtime on QEMU

### 1. Start QEMU VM

Start the **QEMU virtual machine** and log in to Ubuntu using the configured credentials.

---

### 2. Update Package Lists

```bash
sudo apt update
```

---

### 3. Verify Docker and Git Installation

Check whether Docker and Git are installed.

```bash
docker --version
git --version
```

If they are not installed, install them using the documentation links provided above.

---

### 4. Start Docker Service

Start and enable Docker.

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Verify Docker service status:

```bash
sudo systemctl status docker
```

---

### 5. Pull the SDV Runtime Container Image

Download the SDV runtime image.

```bash
docker pull ghcr.io/eclipse-autowrx/sdv-runtime:latest
```

---

### 6. Run the SDV Runtime Container

Run the container using the following command.

```bash
docker run -d -e RUNTIME_NAME="MyRuntimeName" ghcr.io/eclipse-autowrx/sdv-runtime:latest
```

Optional: Run with custom prefix.

```bash
docker run -d -e RUNTIME_PREFIX="Kit-" -e RUNTIME_NAME="MyRuntimeName" ghcr.io/eclipse-autowrx/sdv-runtime:latest
```

#### Runtime Arguments

**RUNTIME_NAME**

This is the runtime ID used to register the runtime in `playground.digital.auto`.

**RUNTIME_PREFIX (Optional)**

Custom prefix for the runtime ID.  
Default prefix is `"Runtime-"`.  
Set it to an empty string if no prefix is required.

---

### 7. Verify the Container

Check whether the container is running.

```bash
docker ps
```

Example output:

```
CONTAINER ID   IMAGE                                   STATUS
abcd1234       ghcr.io/eclipse-autowrx/sdv-runtime     Up 10 seconds
```

To check runtime logs:

```bash
docker logs <container-id>
```

---

### 8. Register Runtime in digital.auto Playground

Open the playground:

https://playground.digital.auto

Steps:

1. Login to the platform
2. Go to **Profile → My Assets**
3. Navigate to **Runtimes**
4. Click **Add Asset**
5. Enter the **Runtime Name** (same as `RUNTIME_NAME`)
6. Select **Type = Runtime**
7. Click **Save**

---

### 9. Verify Runtime Functionality

To verify the runtime:

1. Open any **prototype model**
2. Run the prototype
3. Select the **runtime created above**
4. Execute the code

If the prototype runs successfully, the runtime setup is working correctly.

---

# Verification Commands

Check running containers:

```bash
docker ps
```

Check container logs:

```bash
docker logs <container-id>
```

Stop container if needed:

```bash
docker stop <container-id>
```

---

# Architecture Overview

The runtime is hosted using the following setup.

```
Windows Host
   ↓
WSL (Ubuntu)
   ↓
QEMU Virtual Machine
   ↓
Docker Container
   ↓
SDV Runtime
   ↓
digital.auto Playground
```

---

# Conclusion

This blueprint demonstrates how to:

- Run **SDV Runtime inside a Docker container**
- Host the runtime inside a **QEMU virtual machine**
- Register the runtime in **digital.auto Playground**
- Execute prototypes using the created runtime