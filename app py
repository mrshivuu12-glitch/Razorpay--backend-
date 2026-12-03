from flask import Flask, request, jsonify
import razorpay
import os

app = Flask(__name__)

RAZORPAY_KEY_ID = os.environ.get("RAZORPAY_KEY_ID")
RAZORPAY_KEY_SECRET = os.environ.get("RAZORPAY_KEY_SECRET")

# ⚠️ यहाँ अपनी असली Plan ID डालें (जो plan_XXXXX जैसी होती है)
PLAN_ID = "plan_XXXXXXX" 

client = razorpay.Client(auth=(RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET))

@app.route('/', methods=['GET'])
def home():
    return "Backend is Running!"

@app.route('/api/create-subscription', methods=['POST'])
def create_subscription():
    try:
        subscription = client.subscription.create({
            "plan_id": PLAN_ID,
            "customer_notify": 1,
            "total_count": 12,
            "quantity": 1
        })
        return jsonify({"subscription_id": subscription['id']}), 200
    except Exception as e:
        return jsonify({"error": str(e)}), 500

@app.route('/api/verify-subscription', methods=['POST'])
def verify_subscription():
    try:
        data = request.json
        params_dict = {
            'razorpay_payment_id': data.get('razorpay_payment_id'),
            'razorpay_subscription_id': data.get('razorpay_subscription_id'),
            'razorpay_signature': data.get('razorpay_signature')
        }
        client.utility.verify_subscription_payment_signature(params_dict)
        return jsonify({"status": "success"}), 200
    except Exception as e:
        return jsonify({"status": "failed", "error": str(e)}), 400

@app.route('/api/cancel-subscription', methods=['POST'])
def cancel_subscription():
    try:
        data = request.json
        client.subscription.cancel(data.get('subscription_id'), {"cancel_at_cycle_end": 1})
        return jsonify({"status": "success"}), 200
    except Exception as e:
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    app.run(port=int(os.environ.get("PORT", 5000)))
