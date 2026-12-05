Locust Load Testing Tool

A Python load-testing project using a locustfile.py to generate concurrent HTTP requests.
Requirements

    Python 3.8 or newer
    Locust

bash

pip install locust

Installation
bash

git clone https://github.com/ethiohacker-lab/locust.git
cd locust

Usage

Run Locust with:
bash

locust -f locustfile.py

Then open:
Text

http://localhost:8089

Enter the target host, number of users, and spawn rate, then start the load test.
locustfile.py

Configure the target server and user behavior in locustfile.py before running the test.
Headless mode
bash

locust -f locustfile.py --host https://example.com --users 100 --spawn-rate 10 --run-time 5m

Replace https://example.com with a system you are authorized to test.
Disclaimer

Use this tool only for authorized testing and educational purposes. Running load tests against systems without permission may be illegal or harmful.
