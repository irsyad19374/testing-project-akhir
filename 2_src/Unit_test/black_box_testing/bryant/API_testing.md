1. Searching Laptop memakai API searching ebay
Item id : v1|110592001040|0

<img width="961" height="1031" alt="Screenshot 2026-12-16 220804" src="https://github.com/user-attachments/assets/273b4753-885f-4939-95d3-047856f5a200" />

2. q kosong atau tidak ada 
Expected outcome 400 error

<img width="733" height="1017" alt="Screenshot 2026-12-16 230612" src="https://github.com/user-attachments/assets/bb7bc010-e53b-41b2-b6b0-364f438b88de" />

3. q=%20 (hanya spasi) 

{{base_url}}/buy/browse/v1/item_summary/search?q=%20&limit=5

<img width="717" height="942" alt="Screenshot 2026-12-16 230848" src="https://github.com/user-attachments/assets/f9f966fe-7aa5-41bd-9bd7-438221102247" />

4. Testing limit ebay limit = 0
{{base_url}}/buy/browse/v1/item_summary/search?q=laptop&limit=

<img width="960" height="1028" alt="Screenshot 2026-12-16 231325" src="https://github.com/user-attachments/assets/cc00385a-1c2d-4620-9842-7c15fa0582b4" />

5. testing limit, limit = 200
{{base_url}}/buy/browse/v1/item_summary/search?q=laptop&limit=200

<img width="960" height="1033" alt="Screenshot 2026-12-16 231518" src="https://github.com/user-attachments/assets/8789e781-97d2-4c40-9d31-6fe5c2b9c124" />






