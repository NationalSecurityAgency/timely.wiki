- Test the following using standalone:

1. bin/insert-test-data*.sh
2. bin/get-metric-split-points.sh
3. https://host:port/version returns the correct information
4. https://host:port/webapp/index.html to test the web socket API
5. Install the Timely app into Grafana
  1. Enable the app, test the following with standalone configured with anonymous access enabled, with anonymous access disabled, with client cert, and without client certs (username/password).
  2. Create a Timely datasource
  3. Login ** Skip this when testing anonymous access
  4. View the metrics
  5. Import the test dashboard and confirm metrics show up
