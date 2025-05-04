
### **2. Installation**

This page will detail the steps for installing **BasicUtils**.

````markdown
# Installation

To install **BasicUtils**, follow these simple steps:

### 1. Download via GitHub

Clone the repository and navigate to the `basicUtils` directory:
```bash
git clone https://github.com/wizardstream/basicUtils.git
cd basicUtils
````

### 2. Download via `curl`

Alternatively, you can download the script directly with `curl`. Run the following command to save the script:

```bash
curl -o basicUtils.py https://raw.githubusercontent.com/wizardstream/basicUtils/master/basicUtils.py
```

### 3. Make the Script Executable

To make the script executable directly from your terminal, follow these steps:

* Change the script's permissions to make it executable:

```bash
chmod +x basicUtils.py
```

* Move the script to a directory that’s in your system's `PATH`:

```bash
sudo mv basicUtils.py /usr/local/bin/basicUtils
```

### Running the Script

After installation, you can run the script with the following command:

```bash
basicUtils
```

Note: After moving the script to `/usr/local/bin/`, you won’t need to type `.py`; just use `basicUtils`.
