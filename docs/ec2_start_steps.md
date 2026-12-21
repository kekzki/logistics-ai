1. **Start both instances**
* In **EC2 → Instances**, select both instances → **Instance state** → **Start instance**.
* Note down the **new Public IPv4 address** of:
* **DB Instance** (`<NEW_DB_IP>`)
* **App Server Instance** (`<NEW_APP_IP>`)




2. **Find your current mobile hotspot public IP (PowerShell)**
* Connect your laptop to your mobile hotspot **first**.
* Run this in PowerShell to see your real public IP
```powershell
curl.exe ifconfig.me

```


* *Verification:* It prints a single public IPv4 address (e.g., `106.x.x.x` or `49.x.x.x`).


3. **Update Security Group rules for your hotspot IP**
* Go to **EC2 → Security Groups**:
* **Database SG:** Click **Edit inbound rules** → update the **SSH (`22`)** rule (and the **MSSQL (`1433`)** rule for your laptop, if you want to query locally or check logs) paste `<YOUR_IP>/32` from step 2 → **Save rules**.
* **App Server SG:** Click **Edit inbound rules** → **SSH (`22`)** set to `Anywhere-IPv4 (0.0.0.0/0)` → **Save rules**.


* *Verification:* Run the port check below in PowerShell:
```powershell
Test-NetConnection <NEW_DB_IP> -Port 1433

```


You want to see **`TcpTestSucceeded : True`** *(if it says `False`, either the DB EC2/Docker container isn't up yet, or your Security Group IP didn't save)*.


4. **Start the SQL Server Docker container on the DB Instance**
* SSH into the **DB Instance**:
```bash
ssh -i your-key.pem ubuntu@<NEW_DB_IP>

```


* Run:
```bash
docker start legacy-mssql

```


* *Verification:* Run `docker ps` and confirm `legacy-mssql` shows status `Up` (and `Test-NetConnection <NEW_DB_IP> -Port 1433` on your laptop should now return **`TcpTestSucceeded : True`**).


5. **Update `SQL_SERVER_HOST` on the App Server**
* SSH into the **App Server Instance**:
```bash
ssh -i your-key.pem ubuntu@<NEW_APP_IP>

```


* Open `.env` and update `SQL_SERVER_HOST=<NEW_DB_IP>`:
```bash
nano /home/ubuntu/logistics-ai/.env

```


Save with `Ctrl + O`, `Enter`, `Ctrl + X`.
* Restart Streamlit so it picks up the new DB IP:
```bash
sudo systemctl restart streamlit

```


*(Streamlit itself auto-starts on boot, so you only restart it to load the updated `.env`.)*
* *Verification:* Run `sudo systemctl status streamlit` and confirm it says `active (running)`.


6. **Update your GitHub Secret (only if you plan to run GitHub Actions tomorrow)**
* Go to your repo on GitHub → **Settings** → **Environments** → your environment → update **`EC2_HOST`** to `<NEW_APP_IP>`.



Open **`http://<NEW_APP_IP>:8501`** in your browser and everything will be live again!