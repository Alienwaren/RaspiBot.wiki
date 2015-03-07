Status Shooter is a daemon written for Linux systems, which will help with gathering statistics of robot. For now it gathers data about:

1. Actual CPU frequency
2. Free ram.
3. Temperature of CPU
4. Amount of SWAP used.

There are **4 classes ** used in overall project:
* CCpu
* CRam
* CSwap
* CTemperature
Everyone of them are reading data from files on filesytem and inserts data to Postgre SQL database.

CCpu gathers