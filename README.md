# Lab Day 19 — GraphRAG vs Flat RAG (US EV Company Corpus)

Xây dựng pipeline **GraphRAG** đầy đủ từ corpus văn bản thô và so sánh với **Flat RAG**:
Entity/Relation Extraction → Dedup → Knowledge Graph (NetworkX) → Multi-hop retrieval → Answer,
kèm baseline Flat RAG (vector search) để đối chiếu.

## Cấu hình đã dùng
- **LLM**: OpenRouter `openai/gpt-oss-20b:free` (OpenAI-compatible). Đặt key qua biến môi trường:
  ```bash
  export OPENROUTER_API_KEY=sk-or-v1-...
  ```
  Để chất lượng cao hơn, đổi `OPENROUTER_MODEL = "openai/gpt-4o-mini"` (cần nạp credit).
- **Embedding**: `sentence-transformers` (`all-MiniLM-L6-v2`) — chạy local, miễn phí, offline.
- **Graph**: NetworkX (tùy chọn mirror sang Neo4j).
- **Extraction**: prompt-based JSON triples (tùy chọn LangExtract).

## Chạy
```bash
pip install -q networkx numpy pandas matplotlib requests tqdm openai sentence-transformers
export OPENROUTER_API_KEY=sk-or-v1-...
jupyter nbconvert --to notebook --execute --inplace graphrag_lab.ipynb
```

## Deliverables (kết quả)
1. **Mã nguồn**: [`graphrag_lab.ipynb`](graphrag_lab.ipynb)
2. **Ảnh đồ thị tri thức**: [`knowledge_graph.png`](knowledge_graph.png) — 245 node / 216 cạnh
   (VinFast, NVIDIA, ZEEKR, Polestar, BloombergNEF...).
3. **Bảng so sánh 20 câu hỏi** Flat RAG vs GraphRAG: [`flatrag_vs_graphrag.csv`](flatrag_vs_graphrag.csv)
4. **Phân tích chi phí** (token usage, time): [`cost_analysis.csv`](cost_analysis.csv)

## Tóm tắt chi phí (lần chạy mẫu)
| Hạng mục | Giá trị |
|---|---|
| Docs / chunks | 6 docs / 116 chunks |
| Graph build (extraction) | 18 LLM calls · 18.754 tokens · ~327s |
| Toàn notebook | 61 LLM calls · 70.788 tokens · ~766s · **$0.00** (model free) |
| Flat RAG build | $0 (embedding local) |

**Nhận xét**: GraphRAG trả thêm chi phí extraction một lần để có khả năng truy vấn multi-hop
(nối các thực thể across documents); Flat RAG rẻ hơn nhưng chỉ thấy thông tin trong một đoạn văn.
