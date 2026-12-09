# TC-BOTH-PROJECT
# Test Cases

**Author:** Huynh Quang Tien

Status values: Not Run / Pass / Fail. TC07, TC10 and TC11 were checked locally with curl on 09/12/2026. Run destructive cases on test data only.

## A. AI-Integrated Online Store (WeHome)

| ID | Module | Scenario | Steps | Expected result | Priority | Status |
|---|---|---|---|---|---|---|
| TC01 | Auth | Register with all required fields | Open Register; fill every field with a new email; submit | Account is created and the user profile is saved | High | Not Run |
| TC02 | Auth | Register with a required field empty | Leave phone empty; submit | Error asks to fill in all information; no account is created | Medium | Not Run |
| TC03 | Cart | Add the same product twice | Add product A; add product A again | One cart line with quantity 2 | High | Not Run |
| TC04 | Cart | Quantity below 1 | Set the quantity of a cart item to 0 | Quantity stays at 1 | Medium | Not Run |
| TC05 | Checkout | COD order as guest | Log out; add a product; fill the delivery form; confirm | Order is saved with role Guest and status 'Chờ xử lý'; cart is cleared | High | Not Run |
| TC06 | Checkout | Bank transfer amount | Choose bank transfer | QR amount equals item total + 30,000 VND shipping | High | Not Run |
| TC07 | Order API | Missing delivery data | POST /api/orders without phone | 400; no order is created | High | Pass |
| TC08 | Order API | Tampered total | POST /api/orders with total = 1 for expensive items | Server rejects it or recalculates the total | High | Not Run |
| TC09 | Order API | Complete an order | PATCH /api/orders/:id/status with 'Hoàn thành' | Payment status becomes 'Đã thanh toán'; shipping is delivered | High | Not Run |
| TC10 | Security | Read all orders without login | GET /api/orders with no token | 401/403; no customer data returned | Critical | Pass |
| TC11 | Security | Delete a product without login | DELETE /api/products/:id with no token (test data) | 401/403; product is not deleted | Critical | Pass |
| TC12 | Chatbot | Product suggestion from the catalog | Ask 'gợi ý' plus the name of an existing product | Reply is based on products stored in the shop | High | Not Run |
| TC13 | Chatbot | Off-topic question | Ask about football | Bot politely declines | Medium | Not Run |

## B. Internal RAG Chatbot (LangGraph)

Preconditions: backend, MongoDB and ChromaDB running; OpenAI key set; seeded accounts.

| ID | Module | Scenario | Steps | Expected result | Priority | Status |
|---|---|---|---|---|---|---|
| TC14 | Auth | Login with valid account | POST /api/auth/login with correct credentials | 200; access token and refresh token returned | High | Not Run |
| TC15 | Auth | Login with wrong password | POST /api/auth/login with a wrong password | 401 with a generic message | High | Not Run |
| TC16 | Auth | Reuse an old refresh token | Call /api/auth/refresh twice with the same token | First call succeeds; second returns 401 | High | Not Run |
| TC17 | Auth | Register duplicate email | POST /api/auth/register with an existing email | 400; email already used | Medium | Not Run |
| TC18 | Access | Employee chats in another department | As employee, POST /api/chat/sessions with another departmentId | 403 | Critical | Not Run |
| TC19 | Access | Employee opens another user's chat | GET /api/chat/sessions/:id of another user | 404; no messages returned | Critical | Not Run |
| TC20 | Access | Employee creates a product | As employee, POST /api/products | 403 | High | Not Run |
| TC21 | Knowledge | Employee uploads a document | Upload a PDF to own department | Document waits for manager approval and is not used in answers yet | High | Not Run |
| TC22 | Knowledge | Unsupported file type | Upload an .exe file | Upload is rejected with an error | Medium | Not Run |
| TC23 | RAG | Answer found in a document | Ask a fact contained in an approved, indexed document | Correct answer with the source document shown | High | Not Run |
| TC24 | RAG | Answer not in any document | Ask an internal question with no related document | 'Not found' message; no invented answer; no sources | Critical | Not Run |
| TC25 | Chat API | Empty message | POST /api/chat/sessions/:id/message with spaces only | 400; nothing is saved | Low | Not Run |