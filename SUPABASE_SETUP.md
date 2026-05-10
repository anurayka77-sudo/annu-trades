# Supabase Setup Guide for AnnuTrades

To get your Trading Journal up and running, please follow these steps in your [Supabase Dashboard](https://app.supabase.com/).

## 1. Create Tables

Run the following SQL in the **SQL Editor** of your Supabase project:

> [!CAUTION]
> **IMPORTANT:** When copying the SQL below, **DO NOT** include the backticks (```sql ... ```). Only copy the text *inside* the markers starting from `create extension` down to the end of the policies.

```sql
-- Enable UUID extension
create extension if not exists "uuid-ossp";

-- Create Trades Table
create table public.trades (
    id uuid default uuid_generate_v4() primary key,
    user_id uuid references auth.users(id) on delete cascade not null,
    created_at timestamp with time zone default timezone('utc'::text, now()) not null,
    asset text not null,
    type text check (type in ('Buy', 'Sell')) not null,
    lot_size numeric not null,
    entry_price numeric not null,
    exit_price numeric not null,
    stop_loss numeric not null,
    take_profit numeric not null,
    risk_reward numeric not null,
    result text check (result in ('Profit', 'Loss', 'BreakEven')) not null,
    profit_loss numeric not null,
    session text check (session in ('London', 'New York', 'Asia')) not null,
    
    -- Psychology
    emotion_before text not null,
    emotion_after text not null,
    confidence integer not null,
    mistakes text[] default '{}',
    lessons text,
    rating integer check (rating >= 1 and rating <= 5),
    
    -- Media & Notes
    images text[] default '{}',
    notes text,
    tags text[] default '{}',
    
    -- Date field for calendar
    date_time timestamp with time zone default now() not null
);

-- Set up Row Level Security (RLS)
alter table public.trades enable row level security;

-- Policies
create policy "Users can view their own trades" 
    on trades for select 
    using (auth.uid() = user_id);

create policy "Users can insert their own trades" 
    on trades for insert 
    with check (auth.uid() = user_id);

create policy "Users can update their own trades" 
    on trades for update 
    using (auth.uid() = user_id);

create policy "Users can delete their own trades" 
    on trades for delete 
    using (auth.uid() = user_id);
```

## 2. Troubleshooting "Failed to fetch"

If you see a "Failed to fetch" error in the application:

1. **Check your URL:** Ensure `VITE_SUPABASE_URL` starts with `https://` and ends with `.supabase.co` (no trailing slashes, no spaces, no quotes).
2. **Check your Key:** Ensure `VITE_SUPABASE_ANON_KEY` is correct.
3. **Database Availability:** Ensure your Supabase project is active.
4. **Network:** Try using a different network if possible.

## 3. Storage Setup

1. Go to **Storage** in your Supabase dashboard.
2. Create a new bucket named `trade-images`.
3. Set the bucket to **Public**.
4. Add a policy for the `trade-images` bucket:
   - Allow **Insert** and **Select** for authenticated users.

## 4. Environment Variables

Update your `.env` (or project secrets) with your Supabase credentials:
- `VITE_SUPABASE_URL`: Your project URL.
- `VITE_SUPABASE_ANON_KEY`: Your project anon/public key.

## 5. Authentication

Go to **Authentication** -> **Providers** and enable **Google**. 

**IMPORTANT: Redirect URL Setup**
1. In your Supabase Dashboard, go to **Authentication** -> **URL Configuration**.
2. Add the following URL to **Redirect URLs**:
   - `https://ais-dev-gprjrqbmezson2c72bxe5u-655238839818.asia-southeast1.run.app` (The Development App URL from AI Studio)
   - `https://ais-pre-gprjrqbmezson2c72bxe5u-655238839818.asia-southeast1.run.app` (The Shared App URL from AI Studio)

3. In your **Google Cloud Console** (for Google Login):
   - Add the Authorized Redirect URI: `https://<YOUR_PROJECT_ID>.supabase.co/auth/v1/callback`
