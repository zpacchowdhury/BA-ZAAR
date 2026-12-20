# BA-ZAAR Customer App

বাংলাদেশের Food & Grocery Delivery অ্যাপের প্রথম Customer Mobile App starter.

## চালানোর নিয়ম

```bash
npm install
npx expo start
```

Android/iPhone-এ Expo Go ইনস্টল করে QR code স্ক্যান করুন। Expo চালানোর জন্য কম্পিউটার বা cloud development environment প্রয়োজন।

## বর্তমান অবস্থা
- বাংলা ব্র্যান্ডেড customer app UI
- দরবেশের হাট, ঢাকা ডিফল্ট ডেলিভারি এলাকা
- খাবার ও grocery category, search, product details, cart, checkout
- COD, bKash, Nagad ও Rocket option UI
- demo login ও demo order history

## Production-এর আগে প্রয়োজন
- Cloudflare Worker API ও D1 database সংযোগ
- বাস্তব authentication ও secure token storage
- merchant/rider/admin panels
- payment gateway integration
- live GPS tracking, rider assignment ও push notifications

পেমেন্ট অপশনগুলো এখন UI মাত্র; বাস্তব টাকা সংগ্রহ করে না। ডেলিভারি চার্জ demo rule: ৳500 বা বেশি হলে ফ্রি, অন্যথায় ৳50।
