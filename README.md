# Bobing
Prva probna 
import { useEffect, useMemo, useRef, useState } from "react";

/*****************************************************
 * BOBING — TikTok-style challenges (single-file demo)
 * Features (no backend, all localStorage):
 *  - For You & Following feeds (full-screen swipe up/down)
 *  - Post a challenge (video URL)
 *  - Accept challenge with a response (video or image URL)
 *  - Like ❤️, rate ⭐, and comment 💬 on posts & responses
 *  - Follow/Unfollow creators
 *  - Profile with editable username/bio + your posts & responses
 *  - Global Leaderboard (local, top 100 by score)
 *  - Everything persists in localStorage for quick testing
 *****************************************************/

// ---- Local Storage helpers ----
const LS = {
  user: "bobing_user_v2",
  challenges: "bobing_challenges_v2",
  responses: "bobing_responses_v2", // { [challengeId]: Response[] }
  ratings: "bobing_ratings_v2",     // { [contentId]: { sum, count, byUser:{[username]:stars} } }
  likes: "bobing_likes_v2",         // { [contentId]: string[] }
  comments: "bobing_comments_v2",   // { [contentId]: {ts,user,text}[] }
};

const get = (k, f) => { try { const v = JSON.parse(localStorage.getItem(k)||""); return v ?? f; } catch { return f; } };
const set = (k, v) => localStorage.setItem(k, JSON.stringify(v));

// ---- Seed sample data (first run) ----
const samples = [
  "https://www.w3schools.com/html/mov_bbb.mp4",
  "https://www.w3schools.com/html/movie.mp4",
  "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4",
];
function seedOnce(){
  if(get(LS.challenges, null)) return;
  const now = Date.now();
  const challenges = [
    { id: crypto.randomUUID(), author: "@ajla", title: "Drink a glass of water in 5s", description:"Hydration speed run!", videoUrl: samples[0], createdAt: now-36e5*30 },
    { id: crypto.randomUUID(), author: "@eli", title: "Do 20 perfect push-ups", description:"Chest to floor!", videoUrl: samples[1], createdAt: now-36e5*20 },
    { id: crypto.randomUUID(), author: "@selma", title: "Eat a spicy pepper", description:"🔥🔥🔥", videoUrl: samples[2], createdAt: now-36e5*5 },
  ];
  set(LS.challenges, challenges);
  set(LS.responses, {});
  set(LS.ratings, {});
  set(LS.likes, {});
  set(LS.comments, {});
}
seedOnce();

// ---- Main App ----
export default function BobingApp(){
  const [tab, setTab] = useState("forYou"); // forYou|following|upload|leaderboard|profile
  const [user, setUser] = useState(()=> get(LS.user, { username:"@you", bio:"Challenge me!", followers:["@ajla"], following:["@eli","@selma"] }));
  const [challenges, setChallenges] = useState(()=> get(LS.challenges, []));
  const [responses, setResponses] = useState(()=> get(LS.responses, {}));
  const [ratings, setRatings]   = useState(()=> get(LS.ratings, {}));
  const [likes, setLikes]       = useState(()=> get(LS.likes, {}));
  const [comments, setComments] = useState(()=> get(LS.comments, {}));

  useEffect(()=> set(LS.user, user), [user]);
  useEffect(()=> set(LS.challenges, challenges), [challenges]);
  useEffect(()=> set(LS.responses, responses), [responses]);
  useEffect(()=> set(LS.ratings, ratings), [ratings]);
  useEffect(()=> set(LS.likes, likes), [likes]);
  useEffect(()=> set(LS.comments, comments), [comments]);

  const ctx = { tab,setTab,user,setUser,challenges,setChallenges,responses,setResponses,ratings,setRatings,likes,setLikes,comments,setComments };

  return (
    <div className="h-screen w-full bg-black text-white flex flex-col">
      <TopBar tab={tab} setTab={setTab} />
      {tab==="forYou" && <Feed ctx={ctx} mode="forYou"/>}
      {tab==="following" && <Feed ctx={ctx} mode="following"/>}
      {tab==="upload" && <Upload ctx={ctx}/>} 
      {tab==="leaderboard" && <Leaderboard ctx={ctx}/>} 
      {tab==="profile" && <Profile ctx={ctx}/>} 
      <BottomNav tab={tab} setTab={setTab} />
    </div>
  );
}

// ---- UI: Chrome ----
function TopBar({tab,setTab}){
  return (
    <div className="h-12 flex items-center justify-center gap-5 border-b border-white/10 bg-black/70 sticky top-0 z-20">
      <button className={`px-3 py-1 rounded-full ${tab==='forYou'?'bg-white text-black':'bg-white/10'}`} onClick={()=>setTab('forYou')}>For You</button>
      <button className={`px-3 py-1 rounded-full ${tab==='following'?'bg-white text-black':'bg-white/10'}`} onClick={()=>setTab('following')}>Following</button>
      <div className="absolute left-4 font-black tracking-wider">BOBING</div>
    </div>
  );
}
function BottomNav({tab,setTab}){
  const Item = ({id,label}) => (
    <button onClick={()=>setTab(id)} className={`flex-1 py-2 ${tab===id? 'text-white':'text-white/60'}`}>{label}</button>
  );
  return (
    <div className="h-12 grid grid-cols-5 border-t border-white/10 bg-black/70 sticky bottom-0">
      <Item id="forYou" label="Feed" />
      <Item id="following" label="Following" />
      <Item id="upload" label="Upload" />
      <Item id="leaderboard" label="Top" />
      <Item id="profile" label="Profile" />
    </div>
  );
}

// ---- FEED (full-screen swipe) ----
function Feed({ctx, mode}){
  const { user, challenges, responses, ratings, likes, comments, setRatings, setLikes, setComments } = ctx;
  const data = useMemo(()=>{
    const sorted = [...challenges].sort((a,b)=> b.createdAt - a.createdAt);
    if(mode==='following') return sorted.filter(c=> user.following.includes(c.author));
    return sorted; // forYou
  }, [challenges,mode,user.following]);

  const [i, setI] = useState(0);
  useEffect(()=> setI(0), [mode, data.length]);

  const ch = data[i];

  // Swipe handlers
  const touchStartY = useRef(0);
  const onTouchStart = (e)=>{ touchStartY.current = e.touches[0].clientY; };
  const onTouchEnd = (e)=>{
    const dy = e.changedTouches[0].clientY - touchStartY.current;
    if(Math.abs(dy) < 60) return; // threshold
    if(dy < 0) setI(v=> Math.min(data.length-1, v+1)); else setI(v=> Math.max(0, v-1));
  };
  useEffect(()=>{
    const onWheel = (e)=>{ if(Math.abs(e.deltaY)<10) return; setI(v=> Math.max(0, Math.min(data.length-1, v + (e.deltaY>0?1:-1)))); };
    window.addEventListener('wheel', onWheel, {passive:true});
    return ()=> window.removeEventListener('wheel', onWheel);
  }, [data.length]);

  if(!ch) return <div className="flex-1 flex items-center justify-center opacity-70">No posts yet.</div>;

  const r = ratings[ch.id] || { sum:0, count:0, byUser:{} };
  const avg = r.count? r.sum/r.count : 0;
  const myStars = r.byUser?.[user.username] || 0;

  const postLikedBy = likes[ch.id] || [];
  const isLiked = postLikedBy.includes(user.username);

  const postCmts = comments[ch.id] || [];

  const setRating = (stars)=>{
    const cur = ratings[ch.id] || { sum:0, count:0, byUser:{} };
    const prev = cur.byUser[user.username] || 0;
    const next = { ...cur, sum: cur.sum - prev + stars, count: prev? cur.count : cur.count+1, byUser: { ...cur.byUser, [user.username]: stars } };
    setRatings({ ...ratings, [ch.id]: next });
  };

  const toggleLike = ()=>{
    const setL = new Set(postLikedBy);
    if(isLiked) setL.delete(user.username); else setL.add(user.username);
    setLikes({ ...likes, [ch.id]: Array.from(setL) });
  };

  const addComment = (text)=>{
    if(!text.trim()) return;
    const list = postCmts; const item = { ts: Date.now(), user: user.username, text: text.trim() };
    setComments({ ...comments, [ch.id]: [...list, item] });
  };

  return (
    <div className="flex-1 relative" onTouchStart={onTouchStart} onTouchEnd={onTouchEnd}>
      {/* Fullscreen video */}
      <video key={ch.id} src={ch.videoUrl} className="absolute inset-0 w-full h-full object-cover" autoPlay loop muted controls />

      {/* Overlay */}
      <div className="absolute inset-x-0 bottom-16 px-4 pointer-events-none">
        <div className="bg-black/45 backdrop-blur-sm rounded-2xl p-3 border border-white/10 max-w-xl">
          <div className="flex items-center justify-between">
            <div className="text-sm text-white/80">{ch.author}</div>
            <FollowButton ctx={ctx} author={ch.author} />
          </div>
          <div className="text-lg font-semibold">{ch.title}</div>
          <div className="text-white/80 text-sm">{ch.description}</div>
          <div className="flex items-center gap-2 mt-2">
            <Stars value={myStars} onChange={setRating} />
            <span className="text-sm opacity-80">{avg.toFixed(2)} ({r.count})</span>
          </div>
        </div>
      </div>

      {/* Right actions */}
      <div className="absolute right-3 bottom-24 flex flex-col gap-3">
        <Action onClick={toggleLike}>❤️ {postLikedBy.length}</Action>
        <CommentBox onSubmit={addComment} />
        <AcceptChallenge ctx={ctx} challenge={ch} />
        <div className="bg-white/10 text-xs px-2 py-1 rounded">{i+1}/{data.length}</div>
      </div>

      {/* Responses drawer */}
      <ResponsesList ctx={ctx} challenge={ch} />
    </div>
  );
}

function FollowButton({ctx, author}){
  const { user, setUser } = ctx;
  if(author === user.username) return null;
  const following = user.following.includes(author);
  const toggle = ()=>{
    const arr = new Set(user.following);
    following ? arr.delete(author) : arr.add(author);
    setUser({ ...user, following: Array.from(arr) });
  };
  return <button onClick={toggle} className="pointer-events-auto text-xs bg-white text-black px-2 py-1 rounded">{following? 'Following':'Follow'}</button>;
}

function Stars({value=0, onChange}){
  return (
    <div className="flex gap-1 pointer-events-auto">
      {[1,2,3,4,5].map(s=> (
        <button key={s} onClick={()=> onChange?.(s)} className={`w-7 h-7 rounded ${value>=s? 'bg-yellow-400':'bg-white/30'}`} />
      ))}
    </div>
  );
}
function Action({onClick, children}){
  return <button onClick={onClick} className="pointer-events-auto bg-black/50 border border-white/10 rounded-xl px-3 py-2 text-sm hover:bg-black/70">{children}</button>;
}
function CommentBox({onSubmit}){
  const [open,setOpen] = useState(false); const [t,setT]=useState("");
  if(!open) return <Action onClick={()=>setOpen(true)}>💬</Action>;
  return (
    <div className="pointer-events-auto bg-black/80 border border-white/10 rounded-xl p-2 w-56">
      <textarea value={t} onChange={e=>setT(e.target.value)} placeholder="Add a comment" className="w-full h-16 bg-transparent outline-none text-sm"/>
      <div className="flex gap-2 justify-end mt-1">
        <button onClick={()=>setOpen(false)} className="text-white/70">Close</button>
        <button onClick={()=>{onSubmit?.(t); setT(""); setOpen(false);}} className="bg-white text-black px-2 py-1 rounded">Send</button>
      </div>
    </div>
  );
}

// ---- Accept challenge (responses) ----
function AcceptChallenge({ctx, challenge}){
  const [open, setOpen] = useState(false);
  return open ? (
    <div className="pointer-events-auto bg-black/85 border border-white/10 rounded-xl p-3 w-64">
      <RespondForm ctx={ctx} challenge={challenge} onClose={()=>setOpen(false)} />
    </div>
  ) : (
    <Action onClick={()=>setOpen(true)}>✅ Accept</Action>
  );
}
function RespondForm({ctx, challenge, onClose}){
  const { user, responses, setResponses } = ctx;
  const [url,setUrl]=useState("");
  const [type,setType]=useState("video");
  const [desc,setDesc]=useState("");
  const submit=()=>{
    if(!url.trim()) return alert('Add media URL');
    const r = { id: crypto.randomUUID(), challengeId: challenge.id, author: user.username, mediaUrl: url.trim(), type, description: desc.trim(), createdAt: Date.now() };
    const list = responses[challenge.id] || [];
    setResponses({ ...responses, [challenge.id]: [r, ...list] });
    onClose?.();
  };
  return (
    <div>
      <div className="font-bold mb-1 text-sm">Your response</div>
      <select value={type} onChange={e=>setType(e.target.value)} className="w-full bg-white/10 rounded p-2 text-sm mb-2">
        <option value="video">Video (mp4)</option>
        <option value="image">Image (jpg/png)</option>
      </select>
      <input value={url} onChange={e=>setUrl(e.target.value)} placeholder="Media URL" className="w-full bg-white/10 rounded p-2 text-sm mb-2" />
      <textarea value={desc} onChange={e=>setDesc(e.target.value)} placeholder="Description (optional)" className="w-full bg-white/10 rounded p-2 text-sm h-20 mb-2" />
      <div className="flex gap-2 justify-end">
        <button onClick={onClose} className="text-white/70 text-sm">Cancel</button>
        <button onClick={submit} className="bg-white text-black px-3 py-1 rounded text-sm font-bold">Post</button>
      </div>
    </div>
  );
}

function ResponsesList({ctx, challenge}){
  const { responses, ratings, setRatings, likes, setLikes, comments, setComments, user } = ctx;
  const list = responses[challenge.id] || [];
  if(list.length===0) return null;
  return (
    <div className="absolute left-0 right-0 bottom-0 pb-12">
      <div className="bg-black/55 border-t border-white/10 max-h-56 overflow-auto">
        <div className="px-3 py-2 text-sm opacity-80">Responses ({list.length})</div>
        <div className="grid grid-cols-1 sm:grid-cols-2 gap-2 px-3 pb-3">
          {list.map(item=>{
            const r = ratings[item.id] || { sum:0, count:0, byUser:{} };
            const avg = r.count? r.sum/r.count : 0;
            const my = r.byUser?.[user.username] || 0;
            const likedBy = likes[item.id] || [];
            const liked = likedBy.includes(user.username);
            const cmts = comments[item.id] || [];
            const setRating=(stars)=>{
              const cur = ratings[item.id] || { sum:0, count:0, byUser:{} };
              const prev = cur.byUser[user.username] || 0;
              const next = { ...cur, sum: cur.sum - prev + stars, count: prev? cur.count : cur.count+1, byUser:{...cur.byUser, [user.username]:stars} };
              setRatings({ ...ratings, [item.id]: next });
            };
            const toggleLike=()=>{
              const s=new Set(likedBy); liked? s.delete(user.username) : s.add(user.username);
              setLikes({ ...likes, [item.id]: Array.from(s) });
            };
            const addComment=(text)=>{
              if(!text.trim()) return; const list = comments[item.id]||[];
              setComments({ ...comments, [item.id]: [...list, {ts:Date.now(), user:user.username, text:text.trim()}] });
            };
            return (
              <div key={item.id} className="bg-black/40 border border-white/10 rounded-xl overflow-hidden">
                {item.type==='video' ? (
                  <video src={item.mediaUrl} className="w-full h-44 object-cover" controls muted />
                ) : (
                  <img src={item.mediaUrl} alt="response" className="w-full h-44 object-cover" />
                )}
                <div className="p-2 text-sm">
                  <div className="flex items-center justify-between">
                    <div className="opacity-80">{item.author}</div>
                    <div className="opacity-60">{new Date(item.createdAt).toLocaleString()}</div>
                  </div>
                  <div className="mt-1">{item.description}</div>
                  <div className="flex items-center gap-2 mt-2">
                    <Stars value={my} onChange={setRating} />
                    <span className="opacity-80">{avg.toFixed(2)} ({r.count})</span>
                    <button onClick={toggleLike} className="ml-auto text-xs bg-white/10 px-2 py-1 rounded">❤️ {likedBy.length}</button>
                  </div>
                  <MiniComment onSubmit={addComment} count={cmts.length} />
                </div>
              </div>
            );
          })}
        </div>
      </div>
    </div>
  );
}
function MiniComment({onSubmit, count}){
  const [t,setT]=useState("");
  return (
    <div className="mt-2">
      <div className="text-xs opacity-70 mb-1">Comments ({count})</div>
      <div className="flex gap-1">
        <input value={t} onChange={e=>setT(e.target.value)} placeholder="Write a comment" className="flex-1 bg-white/10 rounded px-2 text-sm"/>
        <button onClick={()=>{onSubmit?.(t); setT("");}} className="bg-white text-black px-2 rounded text-sm">Send</button>
      </div>
    </div>
  );
}

// ---- Upload new challenge ----
function Upload({ctx}){
  const { user, challenges, setChallenges, setTab } = ctx;
  const [title,setTitle]=useState("");
  const [desc,setDesc]=useState("");
  const [url,setUrl]=useState("");
  const submit=()=>{
    if(!title.trim() || !url.trim()) return alert('Add title & video URL');
    const item={ id:crypto.randomUUID(), author:user.username, title:title.trim(), description:desc.trim(), videoUrl:url.trim(), createdAt:Date.now() };
    setChallenges([item, ...challenges]);
    setTitle(""); setDesc(""); setUrl("");
    setTab('forYou');
  };
  return (
    <div className="flex-1 p-4 space-y-3 overflow-auto">
      <h2 className="text-xl font-bold">Post a new challenge</h2>
      <input value={title} onChange={e=>setTitle(e.target.value)} placeholder="Title" className="w-full bg-white/10 p-3 rounded" />
      <textarea value={desc} onChange={e=>setDesc(e.target.value)} placeholder="Description (optional)" className="w-full bg-white/10 p-3 rounded h-28" />
      <input value={url} onChange={e=>setUrl(e.target.value)} placeholder="Video URL (mp4)" className="w-full bg-white/10 p-3 rounded" />
      <div className="text-sm opacity-70">Tip: For testing, use sample mp4 URLs from W3Schools or public CDN.</div>
      <button onClick={submit} className="bg-white text-black px-4 py-2 rounded font-bold">Upload</button>
    </div>
  );
}

// ---- Profile ----
function Profile({ctx}){
  const { user, setUser, challenges, responses } = ctx;
  const myPosts = challenges.filter(c=> c.author===user.username);
  const myResponses = Object.values(responses).flat().filter(r=> r.author===user.username);

  const [name,setName]=useState(user.username);
  const [bio,setBio]=useState(user.bio||"");
  const save=()=> setUser({ ...user, username: name.startsWith('@')? name : '@'+name, bio });

  return (
    <div className="flex-1 overflow-auto">
      <div className="p-4 flex items-start gap-4">
        <div className="w-16 h-16 rounded-full bg-white/20 flex items-center justify-center text-2xl">🤳</div>
        <div className="flex-1">
          <div className="text-lg font-bold">{user.username}</div>
          <div className="text-white/70 text-sm">{user.followers.length} followers • {user.following.length} following</div>
          <div className="text-white/80 text-sm mt-1">{user.bio}</div>
        </div>
      </div>
      <div className="px-4 space-y-2">
        <div className="text-xs uppercase opacity-60">Edit profile</div>
        <input value={name} onChange={e=>setName(e.target.value)} className="w-full bg-white/10 p-3 rounded" />
        <textarea value={bio} onChange={e=>setBio(e.target.value)} className="w-full bg-white/10 p-3 rounded h-20" />
        <button onClick={save} className="bg-white text-black px-4 py-2 rounded font-bold">Save</button>
      </div>
      <div className="p-4">
        <div className="text-lg font-bold mb-2">Your challenges</div>
        <div className="grid grid-cols-2 md:grid-cols-3 gap-2">
          {myPosts.map(p=> <video key={p.id} src={p.videoUrl} className="w-full h-44 object-cover rounded" muted loop controls />)}
          {myPosts.length===0 && <div className="opacity-70 text-sm">No posts yet.</div>}
        </div>
      </div>
      <div className="p-4">
        <div className="text-lg font-bold mb-2">Your responses</div>
        <div className="grid grid-cols-2 md:grid-cols-3 gap-2">
          {myResponses.map(r=> r.type==='video' ? (
            <video key={r.id} src={r.mediaUrl} className="w-full h-44 object-cover rounded" muted loop controls />
          ) : (
            <img key={r.id} src={r.mediaUrl} className="w-full h-44 object-cover rounded" />
          ))}
          {myResponses.length===0 && <div className="opacity-70 text-sm">No responses yet.</div>}
        </div>
      </div>
    </div>
  );
}

// ---- Leaderboard ----
function Leaderboard({ctx}){
  const { challenges, responses, ratings } = ctx;
  // Aggregate per user (posts + responses rated by others)
  const map = new Map();
  const ensure = (u)=>{ if(!map.has(u)) map.set(u,{sum:0,count:0,completions:0}); return map.get(u); };
  challenges.forEach(ch=>{
    const r = ratings[ch.id];
    ensure(ch.author);
    if(r){ map.get(ch.author).sum += r.sum; map.get(ch.author).count += r.count; }
    const resp = (responses[ch.id]||[]);
    resp.forEach(x=>{
      ensure(x.author);
      const rr = ratings[x.id];
      if(rr){ map.get(x.author).sum += rr.sum; map.get(x.author).count += rr.count; }
      // count a completion if someone else rated this response
      const ratedByOther = rr && Object.keys(rr.byUser||{}).some(u=> u!==x.author);
      if(ratedByOther) map.get(x.author).completions += 1;
    });
  });
  const rows = Array.from(map.entries()).map(([user,st])=>{
    const avg = st.count? st.sum/st.count : 0;
    const score = Math.round(avg*100) + st.completions*10;
    return { user, avg, completions: st.completions, score };
  }).sort((a,b)=> b.score-a.score).slice(0,100);

  return (
    <div className="flex-1 p-4 overflow-auto">
      <h2 className="text-xl font-bold mb-3">Top 100 — Global (local demo)</h2>
      <table className="w-full text-sm">
        <thead className="text-white/70">
          <tr><th className="text-left p-2">#</th><th className="text-left p-2">User</th><th className="text-right p-2">Avg ★</th><th className="text-right p-2">Completions</th><th className="text-right p-2">Score</th></tr>
        </thead>
        <tbody>
          {rows.map((r,i)=> (
            <tr key={r.user} className="odd:bg-white/5">
              <td className="p-2">{i+1}</td>
              <td className="p-2">{r.user}</td>
              <td className="p-2 text-right">{r.avg.toFixed(2)}</td>
              <td className="p-2 text-right">{r.completions}</td>
              <td className="p-2 text-right font-bold">{r.score}</td>
            </tr>
          ))}
          {rows.length===0 && <tr><td colSpan={5} className="p-4 opacity-70">Rate some posts to build the board.</td></tr>}
        </tbody>
      </table>
    </div>
  );
}
