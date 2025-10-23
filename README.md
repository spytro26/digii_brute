# Multi-Process OTP Brute Force Tool

This tool uses Node.js clustering to run multiple processes in parallel to test 6-digit OTP range (100000-999999).

## System Requirements

- Node.js (v14 or higher)
- 4GB+ RAM (for 100 processes)
- 8GB+ RAM (for 250 processes)

## Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

## Configuration

Before running, update the target phone number and password in `index-multi.js`:

```javascript
PHONE: "91-7070207533",     // Change to target phone number
NEW_PASSWORD: "@3Hashing",   // Change to desired password diffrent then current one and follows the digii password rules (upper case , lower case , number special symbol , minimum 8 digits and not related to username )
```

## Running the Program

### With 100 Processes

**Descending search (starts from 999999 down to 100000):**

```bash
npm run multi:desc:100
```

**Ascending search (starts from 100000 up to 999999):**

```bash
npm run multi:asc:100
```

**Performance:**

- 100 processes running in parallel
- Each process handles 9,000 OTPs
- Approximate speed: 200-300 OTPs per second
- Estimated time to complete: 50-75 minutes

### With 250 Processes

**Descending search:**

```bash
npm run multi:desc:250
```

**Ascending search:**

```bash
npm run multi:asc:250
```

**Performance:**

- 250 processes running in parallel
- Each process handles 3,600 OTPs
- Approximate speed: 500-750 OTPs per second
- Estimated time to complete: 20-30 minutes

### Two-Machine Setup (Recommended for Maximum Speed)

For fastest results, run on two different machines simultaneously:

**Machine 1 (descending):**

```bash
npm run multi:desc:250
```

**Machine 2 (ascending):**

```bash
npm run multi:asc:250
```

**Combined Performance:**

- Total speed: 1000-1500 OTPs per second
- Estimated time to complete: 10-15 minutes
- Both machines will stop automatically when either finds the correct OTP

## Understanding the Output

During execution, you will see:

```
[Worker 1] FAILED OTP: 999999 | Status: 400
[Worker 2] FAILED OTP: 996400 | Status: 400
[Worker 3] FAILED OTP: 992800 | Status: 400
```

- Status 400 = Wrong OTP (expected)
- Status 200 = Correct OTP found (program will stop all workers automatically)

When the correct OTP is found:

```
SUCCESS! VALID OTP FOUND!
Worker 125 found the correct OTP!
OTP: 545678
Status Code: 200
```

## Stopping the Program

Press `Ctrl+C` to stop all processes gracefully.

## Time Estimates Summary

| Configuration  | Processes | Speed (OTPs/sec) | Total Time    |
| -------------- | --------- | ---------------- | ------------- |
| Single Machine | 100       | 200-300          | 50-75 minutes |
| Single Machine | 250       | 500-750          | 20-30 minutes |
| Two Machines   | 100 each  | 400-600          | 25-40 minutes |
| Two Machines   | 250 each  | 1000-1500        | 10-15 minutes |

Note: Times are estimates based on network speed and API response time. No rate limiting delays are applied as backend has no rate limiting protection.

## How It Works

The program divides the 900,000 possible OTPs (100000-999999) evenly among all processes:

- 100 processes: Each tests 9,000 OTPs
- 250 processes: Each tests 3,600 OTPs

Each process works independently and sequentially through its assigned range. When any process finds the correct OTP (receives HTTP 200), it signals all other processes to terminate immediately.

## Troubleshooting

**Out of memory errors:**

- Reduce number of processes
- Use 100 instead of 250

**No output or frozen:**

- Check internet connection
- Verify API endpoint is accessible

**All OTPs tested without success:**

- Verify phone number and API endpoint are correct
- OTP may have expired or changed
  ## Reccomendation
-  start with 50 process from ascending and 50 from descending from another machine in such case cloudflare will not be able to detect and we can acess account of any user withing a hour without getting into eyes . 
