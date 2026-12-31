# AI Trainer setup
1. GitHub > Settings > Developer settings > OAuth Apps > New. Callback: https://YOUR-SITE/callback
2. modal.com par account banao, phir: pip install modal && modal setup && modal deploy trainer.py
3. Ye code GitHub par daalo. vercel.com > Add New > Project > repo import karo. Environment Variables:
   GITHUB_CLIENT_ID, GITHUB_CLIENT_SECRET, SESSION_SECRET (lamba random text),
   ALLOWED_USERS (aapka GitHub username), MODAL_TOKEN_ID, MODAL_TOKEN_SECRET
4. Deploy ke baad Vercel domain ko OAuth callback me daalo: https://YOUR-APP.vercel.app/callback
5. sample.jsonl apne public repo me daalkar test karo.

Local test: HTTPS_ONLY=0 set karo, callback http://localhost:8000/callback, uvicorn main:app
