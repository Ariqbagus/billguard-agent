# On-chain evidence — billguard-agent (QoreChain Diana testnet)

Accounts:
- Owner: qor18lv80kpv4gpsf2zgv3efztnhrgef9v9x0mlt3l (holds the money, sets the rules)
- Gas wallet: qor1rd98zm5f3znsanjcp69dtt679w6m4jw9zcm83u (pays the agent's fees)
- Vendor (payee): qor16gvzjk0fxh6ld5thhy9cy4fqmlt7u2cs9kd7n9
- Agent key: ed25519 a988f65980639e16... (public fingerprint only)

Funding note: the dashboard faucet allows one claim per 24 hours per
dashboard account, so only the Quantum Pass account was faucet-funded.
The owner (20 QOR, tx 320195F82692939EADF91C60F76A1F41FF512335118DB64004BD9DE1577ACF3F)
and the gas wallet (5 QOR, tx A20FE06B99E1DB90A03530B0666BE0E934620E3C2B23DCBFA552D3225ED27233)
were funded by plain transfers from that account.

Key registration:
- Owner: 87BAF370AE0B58F7777F721A6598EF658A878046C3642C0167586C015DEA491D
- Gas wallet: 5975BBB7A280D9D3BFAA0BB6E8BF36FF1A6602A51095F2984318B47D88864A54

Link (max 1 QOR per payment, 3 QOR per day, 24 h):
08939CA4E2E9BE399ED0CFE4C76B9AAAB2C8F8FA1AAB2AD498CF578E7E75C10C — hybrid ML-DSA-87: verified

Bill run (bills.json, full log in run-output.txt):
- PAID 0.8 QOR, VPS hosting: E5F34841959C467520C4F481F2773BA788E60BD835D58097F95892CD8A1EF8C3
- PAID 0.5 QOR, Domain renewal .id: DF8240B1F8FA1D442423049EA5D67F3C5CF5E89199EC873FFD7BAC9D97E02B59
- REFUSED BY THE CHAIN 5 QOR, unknown invoice, per-tx limit exceeded: 74A82140CFBB23A3591B170AA5DEE76E8CE4706BCBD6BC2271ABF8136EB52D43
- PAID 1 QOR, API credits top-up: 51A833C303366FAE37FE88D54A845CA5BBCE3F0FC5C73573811A8CDFB9EDD8CB
- REFUSED BY THE CHAIN 0.9 QOR, monitoring, daily limit exceeded: B19F7A01B4CA0CD31F77CD15851BA3CABB1A0AFBD530940BD79B1CAD0BE48570

Revoke: E6F569F7C3A71A2E90A76FB2A9508CB34FC12E7CDB5348D24F751329EFFEC15F
Post-revoke pay attempt: REFUSED BY THE CHAIN (linked key is unbound or revoked)
