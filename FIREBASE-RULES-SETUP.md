# Firebase Realtime Database Rules — Setup

`PERMISSION_DENIED` ნიშნავს, რომ Realtime Database-ის უსაფრთხოების წესები კრძალავს
ჩაწერას (ლაიქი, კომენტარი, ინიციატივა, ჩატი და ა.შ.). ქვემოთ მოცემული წესების ჩასმის
შემდეგ ყველაფერი იმუშავებს.

> `PERMISSION_DENIED` means the Realtime Database security rules block writes (likes,
> comments, initiatives, chat, etc.). Paste the rules below to fix it.

---

## როგორ გავაკეთო / How to apply

1. გახსენი [Firebase Console](https://console.firebase.google.com/) → პროექტი **alte-edu**.
2. მარცხენა მენიუში: **Build → Realtime Database**.
3. ზემოთ აირჩიე ჩანართი **Rules**.
4. ჩასვი ქვემოთ მოცემული JSON (მთლიანად ჩაანაცვლე არსებული) და დააჭირე **Publish**.

---

## რეკომენდებული წესები / Recommended rules

ღია წაკითხვა სიახლეებსა და ღონისძიებებზე (სტუმრებისთვისაც), ხოლო ჩაწერა მხოლოდ
ავტორიზებული მომხმარებლებისთვის.

```json
{
  "rules": {
    "users": {
      ".read": "auth != null",
      "$uid": {
        ".write": "auth != null"
      }
    },
    "blogPosts": {
      ".read": true,
      ".write": "auth != null"
    },
    "events": {
      ".read": true,
      ".write": "auth != null"
    },
    "initiatives": {
      ".read": true,
      ".write": "auth != null"
    },
    "communityMsgs": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "notifications": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "sponsors": {
      ".read": true,
      ".write": "auth != null && root.child('users').child(auth.uid).child('role').val() === 'admin'"
    },
    "exchangePrograms": {
      ".read": true,
      ".write": "auth != null && root.child('users').child(auth.uid).child('role').val() === 'admin'"
    },
    "feedback": {
      ".read": "auth != null && root.child('users').child(auth.uid).child('role').val() === 'admin'",
      ".write": "auth != null"
    },
    "shopOrders": {
      ".read": "auth != null && root.child('users').child(auth.uid).child('role').val() === 'admin'",
      "$orderId": {
        ".write": "auth != null"
      }
    },
    "stories": {
      ".read": true,
      ".write": "auth != null && root.child('users').child(auth.uid).child('role').val() === 'admin'"
    }
  }
}
```

> `shopOrders` — სტუდენტი ქმნის შეკვეთას (ნივთის შეძენისას), კითხულობს და მართავს
> (გაცემულად მონიშვნა/წაშლა) მხოლოდ ადმინი. შეკვეთა შეიცავს მყიდველის სახელს, გვარს და
> გადასაცემ ნივთს.

> `feedback` — ნებისმიერი ავტორიზებული მომხმარებელი წერს (გზავნის გამოხმაურებას),
> კითხულობს მხოლოდ ადმინი. ლიდერბორდი იყენებს `users`-ს (უკვე დაფარულია), ხოლო
> ყოველდღიური ბონუსი/streak ინახება `users/$uid`-ში.

> სპონსორებსა და გაცვლით პროგრამებს ხედავს ყველა, თუმცა ამატებს/შლის მხოლოდ ადმინი.
> ქოინები და მაღაზიის შეკვეთები ინახება `users/$uid/coins` და `users/$uid/orders`-ში —
> ეს უკვე დაფარულია `users` წესით (მომხმარებელი წერს თავის კვანძში, ადმინი — ნებისმიერში).

---

## სწრაფი (ნაკლებად მკაცრი) ვარიანტი / Quick (less strict) variant

თუ მხოლოდ ტესტირება გინდა — ნებისმიერ ავტორიზებულ მომხმარებელს შეუძლია ყველაფრის
ჩაწერა, წაკითხვა ღიაა:

```json
{
  "rules": {
    ".read": true,
    ".write": "auth != null"
  }
}
```

> ⚠️ ეს მარტივი ვარიანტი არ არის უსაფრთხო პროდაქშენისთვის, რადგან ნებისმიერ
> ავტორიზებულ მომხმარებელს შეუძლია ნებისმიერი მონაცემის შეცვლა/წაშლა.

---

## შენიშვნა / Note

- ლაიქი/კომენტარი/ჩატი მუშაობს მხოლოდ **შესული** (ავტორიზებული) მომხმარებლისთვის.
- შეტყობინებები (`notifications`) საჭიროებს ჩაწერის უფლებას, რადგან კომენტარის/პოსტის
  დროს სისტემა სხვა მომხმარებლებსაც უგზავნის notification-ს.
- წესების შენახვის (Publish) შემდეგ დაარეფრეშე გვერდი.
