### EC2 Restart Checklist

1. **Start the EC2 instance**
* Go to **AWS EC2 Console** → **Instances** → select **`db-server`** → **Instance state** → **Start instance**.
* Copy the **new Public IPv4 address** once the state shows **Running**.


2. **Update AWS Security Group (`fde-db-sg`) if your Wi-Fi/hotspot IP changed**
* Go to **Security Groups** → **`fde-db-sg`** → **Edit inbound rules**.
* Update **Port 22 (SSH)** and **Port 1433 (MSSQL)** to **My IP** (or your exact IPv4 `/32` from `curl.exe -4 ifconfig.me`) → **Save rules**.
* *Leave the `fde-app-sg` rule on port 1433 untouched.*


3. **SSH in & start the MSSQL container**
Run from PowerShell inside `C:\Users\KETAKI\.ssh`:
```powershell
ssh -i "db-key.pem" ubuntu@<NEW_PUBLIC_IP>

```

4. **Update your local project `.env` file**
Change only the host IP to the new one:
```env
SQL_SERVER_HOST=<NEW_PUBLIC_IP>

```


5. **Update your VS Code MSSQL connection**
* In the **SQL Server** sidebar, right-click **`cloud-legacy-mssql`** → **Edit Connection**.
* Replace **Server name** with `<NEW_PUBLIC_IP>` (keep Port `1433`, User `sa`, and **Trust server certificate** checked) and reconnect.


6. **Quick connectivity test (if Python or VS Code times out)**
```powershell
Test-NetConnection -ComputerName <NEW_PUBLIC_IP> -Port 1433

```


*You should see `TcpTestSucceeded : True`. (If campus Wi-Fi blocks port 1433, switch to your phone hotspot.)*

---

**When you're done working:** Go to **EC2 Console** → **`db-server`** → **Instance state** → **Stop instance** 