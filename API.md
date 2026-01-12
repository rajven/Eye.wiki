---

# 📡 API Documentation

## 🔐 Authentication
All API requests must include **both** authentication parameters:

- `login` - Your username (e.g., `admin`)
- `api_key` - Your secret API key

**Example:**
```bash
curl "http://your-server/api.php?login=admin&api_key=YOUR_API_KEY&get=user_auth&mac=aa:bb:cc:dd:ee:ff"
```

> 💡 **Security Note**: Always use HTTPS in production to protect your credentials!

---

## 📋 Available Endpoints

### 🔍 Get Single Record
**Endpoint:** `get=table_record`  
**Required parameters:**
- `table` - Table name
- `id` - Record ID

**Example:**
```bash
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=table_record&table=user_list&id=123" -O -
```

### 📊 Get Records List
**Endpoint:** `get=table_list`  
**Parameters:**
- `table` - Table name (required)
- `filter` - JSON filter (optional, e.g., `{"building_id":"5"}`)
- `limit` - Records per page (default: 1000, max: 1000)
- `offset` - Pagination offset (default: 0)

**Examples:**
```bash
# Get all buildings
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=table_list&table=building" -O -

# Get devices with pagination
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=table_list&table=devices&limit=50&offset=100" -O -
```

### 👤 Get User Details
**Endpoint:** `get=user`  
**Required parameter:**
- `id` - User ID

**Example:**
```bash
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=user&id=42" -O -
```

### 🔌 Get Auth Record
**Endpoint:** `get=user_auth`  
**Required (one of):**
- `id` - Auth record ID, OR
- `ip` - IP address, OR
- `mac` - MAC address

**Examples:**
```bash
# By MAC (as in your example)
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=user_auth&mac=be:26:81:f5:db:35" -O -

# By IP
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=user_auth&ip=192.168.1.100" -O -
```

### 🌐 DHCP Records
**Endpoints:**
- `get=dhcp_all` - All DHCP records
- `get=dhcp_subnet` - Records for specific subnet

**Parameters:**
- `subnet` - Required for `dhcp_subnet` (e.g., `192.168.1.0`)
- `limit`/`offset` - For pagination

**Example:**
```bash
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=dhcp_subnet&subnet=192.168.1.0&limit=100" -O -
```

### ✏️ Update User
**Endpoint:** `send=update_user`  
**Method:** POST or GET  
**Required parameters:**
- `id` - User ID
- `data` - JSON with fields to update

**Allowed fields:** `login`, `fio`, `enabled`, `blocked`, `ou_id`, `filter_group_id`, `queue_id`, `day_quota`, `month_quota`, `permanent`

**Example:**
```bash
# Using wget with POST
wget --post-data="login=admin&api_key=X6kb80ppezGSJtsHf2S1&send=update_user&id=42&data={\"enabled\":0}" \
     "http://127.0.0.1/api.php" -O -
```

### 📡 Send DHCP Event
**Endpoint:** `send=dhcp`  
**Required parameters:**
- `ip` - IP address
- `mac` - MAC address
- `action` - `1` (add) or `0` (delete), default: `1`
- `hostname` - Optional DHCP hostname

**Example:**
```bash
wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&send=dhcp&ip=192.168.1.100&mac=aa:bb:cc:dd:ee:ff&action=1" -O -
```

---

## 🗃️ Supported Tables
Available for `get=table_record` and `get=table_list`:
- `building`
- `devices` 
- `device_models`
- `ou`
- `queue_list`
- `subnets`
- `user_auth`
- `user_list`
- `vendors`

---

## 📦 Response Format
**Success (HTTP 200):**
```json
{"id":123,"field":"value",...}
```

**Error (HTTP 400/404/500):**
```json
{"error":"Description"}
```

---

## ⚠️ Important Notes
1. **MAC addresses** are automatically normalized to `aa:bb:cc:dd:ee:ff` format
2. **IP addresses** must be valid IPv4
3. **Maximum 1000 records** per request (use `limit`/`offset` for pagination)
4. **All string inputs** are sanitized automatically
5. **API keys are case-sensitive**

---

> ℹ️ **Your working example:**  
> ```bash
> wget "http://127.0.0.1/api.php?login=admin&api_key=X6kb80ppezGSJtsHf2S1&get=user_auth&mac=be:26:81:f5:db:35" -O - | jq
> ```

*Documentation updated: January 2026*