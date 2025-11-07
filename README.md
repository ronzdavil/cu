# 📸 Auto Camera Capture Website (Supabase + Vercel)

This project captures 5 photos using your device camera and uploads them automatically to Supabase Storage.

## 🚀 Setup Steps

1. **Create Supabase project**
   - Go to [supabase.com](https://supabase.com)
   - Create a new project and a storage bucket named `photos`
   - Copy your `Project URL` and `anon public key`

2. **Environment Variables (on Vercel)**
   - Add these in your project settings:

     ```
     NEXT_PUBLIC_SUPABASE_URL = https://your-project.supabase.co
     NEXT_PUBLIC_SUPABASE_KEY = your_anon_key
     ```

3. **Deploy**
   - Push this folder to GitHub
   - Import into [Vercel](https://vercel.com/import)
   - Framework preset: Other

4. **Usage**
   - Visit your deployed site `/index.html` to capture 5 photos.
   - View uploaded photos at `/gallery.html`.

Enjoy! 🎉
