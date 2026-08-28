# rag-medical-qa-system
RAG-based AI system for medical Q&amp;A using the Merck Manual
RAG-Based Medical Q&A System

The problem: Healthcare professionals and patients often need fast, accurate answers to specific medical questions — treatment protocols, diagnostic criteria, or condition-specific guidance — without manually searching through lengthy clinical references. This project explores how AI can make trusted medical reference material more accessible and immediately useful.

What I built: A Retrieval-Augmented Generation (RAG) system that answers medical questions by pulling directly from the Merck Manual, a trusted clinical reference, rather than relying on an AI model's general training knowledge alone. The system was tested against real clinical scenarios, including sepsis protocol, appendicitis diagnosis, and treatment guidance for conditions like hair loss, brain injury, and leg fractures.

How it works: Rather than asking an AI model to answer from memory (which risks inaccurate or "hallucinated" responses), this system first retrieves the most relevant sections of the source medical text, then uses that retrieved material to generate a grounded, source-backed answer. The technical pipeline includes:

Breaking the source document into meaningful text segments
Converting those segments into vector embeddings (numerical representations that capture meaning, not just keywords)
Storing them in a vector database for fast, relevant retrieval
Using prompt engineering to guide the AI model in generating clear, accurate answers from the retrieved content
Evaluating each answer for groundedness (is it actually supported by the source material?) and relevance (does it answer what was asked?)

Why this approach matters: In a field like healthcare, an AI system's answers need to be traceable back to a trusted source, not just plausible-sounding. This project was designed specifically to test and evaluate that kind of accountability — measuring not just whether the AI gave an answer, but whether that answer could be verified against the original clinical text.

Key takeaway: This project demonstrates practical, hands-on experience with the core techniques behind trustworthy AI systems in high-stakes domains — retrieval, grounding, and rigorous output evaluation — skills directly relevant to any organization looking to deploy AI responsibly rather than simply quickly.
