Title: Distributed Ledger Technology (DLT) Based Data Compilation

Names of the members of your team: Liu Yang & Jae Woo Ha
Project idea along with a short description: We will build a DLT-base tool that derives new information according to the a given set of rules.
Objective: I would like to build a DLT-based Proof-Of-Concept, which I’m interested in pursuing further as a real product
Steps: It will follow the steps as per below:
By using the existing technology (example: R3’s Corda: https://github.com/corda/cordapp-template-java), set up at least three nodes (Node A, Node B, Node C)
Each node will crawl data from different sources available online
Source for Node A: https://www.sfc.hk/web/EN/regulatory-functions/market-infrastructure-and-trading/short-position-reporting/aggregated-short-positions-of-specified-shares.html
Source for Node B: https://www.jpx.co.jp/english/markets/public/short-selling/index.html
Node A will send its data to Node C
Node B will send its data to Node C
Node C will compile data and generate new info (i.e. summary of data from Node A and Node B for high-level comparison)
(Optional) Node C will show the result on a web page or a messenger chat
