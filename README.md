# dreamai
export default {

  async fetch(request, env) {

    const corsHeaders = {

      "Access-Control-Allow-Origin": "*",

      "Access-Control-Allow-Methods": "POST, OPTIONS",

      "Access-Control-Allow-Headers": "Content-Type"

    };

    const jsonResponse = (data, status = 200) => {

      return new Response(JSON.stringify(data), {

        status,

        headers: {

          ...corsHeaders,

          "Content-Type": "application/json"

        }

      });

    };

    if (request.method === "OPTIONS") {

      return new Response(null, { headers: corsHeaders });

    }

    if (request.method !== "POST") {

      return jsonResponse({

        message: "DreamAI is ready!"

      });

    }

    try {

      if (!env.OPENROUTER_API_KEY) {

        return jsonResponse({

          error: "مفتاح OpenRouter غير موجود في Cloudflare"

        }, 500);

      }

      const body = await request.json();

      if (!body.messages || !Array.isArray(body.messages)) {

        return jsonResponse({

          error: "الرسائل غير موجودة أو غير صحيحة"

        }, 400);

      }

      const response = await fetch(

        "https://openrouter.ai/api/v1/chat/completions",

        {

          method: "POST",

          headers: {

            "Authorization": `Bearer ${env.OPENROUTER_API_KEY}`,

            "Content-Type": "application/json",

            "HTTP-Referer": "https://6vmvw9pbcc-beep.github.io/dreamai/",

            "X-Title": "DreamAI"

          },

          body: JSON.stringify({

            model: "openrouter/free",

            messages: body.messages

          })

        }

      );

      const data = await response.json();

      if (!response.ok) {

        return jsonResponse({

          error: "OpenRouter API Error",

          details: data

        }, response.status);

      }

      return jsonResponse(data);

    } catch (error) {

      return jsonResponse({

        error: "DreamAI Error",

        details: error.message

      }, 500);

    }

  }

};