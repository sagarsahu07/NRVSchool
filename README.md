# Nirmala Rani Vidyalaya website (Astro)

## Apne computer par chalayein
1. Node.js (LTS) install karein
2. `npm install`
3. `npm run dev`, phir http://localhost:4321 kholein

## Jaankari badalna
| Kya | File |
|---|---|
| Naam, phone, email, address, links | src/data/school.json |
| Principal, teachers | src/data/people.json |
| Fees | src/data/fees.json |
| Photos | public/images/ aur src/data/gallery.json |
| Notices | src/content/notices/ |
| Rang aur font | src/styles/theme.css |

`[ ]` wali har jagah asli jaankari se bharein.

## Images (launch se pehle)
Lab, computer lab, library, classroom aur annual function ki images AI se bani hain aur abhi
chhoti (200px) preview quality mein hain. Canva se badi file download karke usi naam se
public/images/ mein rakh dein. Asli photo daalne par gallery.json mein "sample": false karein.

## Enquiry form
web3forms.com se access key lekar school.json ke "formAccessKey" mein daalein.
Key khali hone par form kuch nahi bhejta.

## Deploy (Cloudflare)
GitHub par push karein, Cloudflare mein repo connect karein.
Build command `npm run build`, output folder `dist`.

## Admin panel
pagescms.org par GitHub se login karke repo chunein. Settings .pages.yml mein hain.
