Welcome to the diskann-age-demo wiki!

# Source the ~/.bashrc file if it exists
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
fi



curl -o ~/.git-completion.bash https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash


# Enable Git autocompletion
if [ -f ~/.git-completion.bash ]; then
    . ~/.git-completion.bash
fi

touch ~/.bashrc
echo "source ~/.git-completion.bash" >> ~/.bashrc
source ~/.bashrc



Relational (SQL)
	•	PostgreSQL — Extensions: pgvector (ANN: HNSW/IVF; DiskANN in some builds), AGE (graph).
	•	Oracle Database 23ai — Built-in: AI Vector Search (native vector type & index).
	•	MySQL HeatWave — Built-in: HeatWave Vector Store.

Non-relational
	•	MongoDB Atlas — Built-in: Atlas Vector Search (vector indexes).
	•	Elasticsearch — Built-in/Plugin: kNN via dense_vector (HNSW).
	•	Redis (Redis Stack) — Module: RediSearch vector similarity (HNSW/FLAT).

Legend: extension (adds features inside the DB), module/plugin (installable add-on), built-in (native feature).


	•	Relational (SQL) → Truth & structure.
Think: consistent, well-defined data and business rules; single source of truth.
Great for: transactions (orders/payments), inventory, accounting, reporting/analytics, joins across tables.
Not great for: fast-changing messy schemas, web-scale key/value workloads, fuzzy “similar by meaning” search, multi-hop graph logic.



	•	Non-relational (NoSQL) → Flexibility & speed.
Think: fast-changing, messy data at huge scale.
Great for: user profiles, sessions/carts, logs/IoT, activity feeds.
Not great for: multi-table transactions, complex joins.
	•	Vector DB → Meaning & similarity.
Think: “find things that feel alike.”
Great for: semantic search, RAG, recommendations, near-duplicate/visual similarity.
Not great for: exact counts/ledger accuracy, heavy reporting, classic filters/joins.

One-liner to remember: Relational = truth, NoSQL = speed & flexibility, Vector = meaning. Most real apps mix them.


Great prompt. In plain English, vector search shines when you want to find things by meaning/vibe, not exact words or fields:
	•	Synonyms & paraphrases: “money back” ≈ “refund” ≈ “issue a credit” → find all of them without the exact term.
	•	Cross-language: Ask in English, get the right Spanish (or Hindi) doc.
	•	Unlabeled media: Drop a photo of a shoe and find visually similar shoes—even if nothing is tagged.
	•	Contextual intent: “policies that allow remote work” even if the phrase “remote allowed” isn’t written.
	•	Near-duplicate by meaning: spot duplicate articles/emails that are worded differently.
	•	“Find things like this” recommendations: documents/products/troubleshooting tickets with the same feel.
	•	Multimodal matches: image→image, text→image, audio→audio by similarity.

Why relational/NoSQL struggle here:
	•	They excel at exact matches and filters (emails, orders, profiles).
	•	They don’t “understand” synonyms, context, or visuals; to mimic it, they’d scan everything (too slow) or need heavy, manual tagging.

Rule of thumb for your slide:
If the ask is “find by meaning, not by exact words/fields,” that’s a vector search job.

