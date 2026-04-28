import { useState } from "react";

export default function RStyleAI() { const [question, setQuestion] = useState(""); const [response, setResponse] = useState(""); const [language, setLanguage] = useState("en"); const [image, setImage] = useState(null); const [outfits, setOutfits] = useState([]);

const OPENAI_API_KEY = "YOUR_OPENAI_API_KEY"; // 🔐 Add your key here

const handleAsk = async () => { if (!question) return;

try {
  const res = await fetch("https://api.openai.com/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${OPENAI_API_KEY}`,
    },
    body: JSON.stringify({
      model: "gpt-4o-mini",
      messages: [
        {
          role: "system",
          content: `You are a premium AI fashion stylist. Respond in ${language}. Also suggest 3 outfit ideas.`
        },
        {
          role: "user",
          content: question
        }
      ]
    }),
  });

  const data = await res.json();
  const text = data.choices[0].message.content;
  setResponse(text);

  // Demo multiple outfit images
  setOutfits([
    "https://images.unsplash.com/photo-1520975922284-9f8c0d6b0a64",
    "https://images.unsplash.com/photo-1490481651871-ab68de25d43d",
    "https://images.unsplash.com/photo-1503342217505-b0a15ec3261c"
  ]);

} catch (err) {
  setResponse("Error. Try again.");
}

};

const handleImageUpload = (e) => { const file = e.target.files[0]; if (file) { setImage(URL.createObjectURL(file));

// Future: send image to AI vision API
  setResponse("✨ Based on your photo, soft pastel outfits with minimal makeup will suit you beautifully!");
}

};

return ( <div className="min-h-screen bg-gradient-to-br from-black via-purple-900 to-pink-900 text-white p-6"> <div className="max-w-5xl mx-auto text-center"> <h1 className="text-5xl font-bold mb-4 tracking-wide">Rêvya ✨</h1> <p className="text-lg text-gray-300 mb-8"> Luxury AI fashion assistant for aesthetic outfits, makeup, and styling. </p>

<div className="bg-white text-black rounded-2xl shadow-2xl p-6">
      <select
        className="mb-4 p-2 rounded-xl border"
        value={language}
        onChange={(e) => setLanguage(e.target.value)}
      >
        <option value="en">English</option>
        <option value="ko">Korean</option>
        <option value="ja">Japanese</option>
        <option value="hi">Hindi</option>
        <option value="ml">Malayalam</option>
        <option value="ta">Tamil</option>
      </select>

      <textarea
        placeholder="Ask for outfit ideas, makeup looks..."
        className="w-full p-4 rounded-xl border mb-4"
        value={question}
        onChange={(e) => setQuestion(e.target.value)}
      />

      <button
        onClick={handleAsk}
        className="bg-black text-white px-6 py-2 rounded-xl hover:bg-gray-800"
      >
        Ask AI
      </button>

      {response && (
        <div className="mt-6 text-left bg-gray-100 p-4 rounded-xl">
          <p>{response}</p>
        </div>
      )}

      <div className="mt-6">
        <p className="mb-2 font-semibold">Upload your photo:</p>
        <input type="file" onChange={handleImageUpload} />
        {image && (
          <img src={image} alt="preview" className="mt-4 rounded-xl max-h-60 mx-auto" />
        )}
      </div>

      <div className="mt-8 grid grid-cols-1 md:grid-cols-3 gap-4">
        {outfits.map((img, i) => (
          <div key={i}>
            <img src={img} className="rounded-xl" />
            <a
              href="https://www.amazon.in/"
              target="_blank"
              className="block mt-2 bg-pink-600 text-white px-4 py-2 rounded-xl"
            >
              Buy this look
            </a>
          </div>
        ))}
      </div>
    </div>

    <div className="mt-10 text-gray-400">
      <p>Monetization Ready: Affiliate Links | Ads | Premium Login (Next)</p>
    </div>
  </div>
</div>

); }
