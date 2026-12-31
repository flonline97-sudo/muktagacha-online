function setStatus(id, text, isError = false) {
  const el = document.getElementById(id);
  if (!el) return;
  el.textContent = text;
  el.style.color = isError ? "#fca5a5" : "#86efac";
}

document.getElementById("contactForm").addEventListener("submit", async function (e) {
  e.preventDefault();
  if (!WEB3FORMS_ACCESS_KEY || WEB3FORMS_ACCESS_KEY.includes("YOUR_")) {
    setStatus("contactStatus", "Web3Forms Access Key বসানো হয়নি। 01821265004-এ WhatsApp করুন।", true);
    return;
  }

  const name = document.getElementById("contactName").value.trim();
  const phone = document.getElementById("contactPhone").value.trim();
  const msg = document.getElementById("contactMessage").value.trim();
  setStatus("contactStatus", "পাঠানো হচ্ছে...");

  const ok = await sendFormToEmail(
    {
      subject: `মুক্তাগাছা অনলাইন সাপোর্ট বার্তা - ${name}`,
      from_name: name,
      phone: phone,
      message: `নাম: ${name}\nফোন: ${phone}\nবার্তা: ${msg}`
    },
    "আপনার বার্তাটি পাঠানো হয়েছে!"
  );

  if (ok) {
    setStatus("contactStatus", "আপনার বার্তাটি পাঠানো হয়েছে!");
    this.reset();
  } else {
    setStatus("contactStatus", "সাবমিট হয়নি—01821265004 নম্বরে কল বা WhatsApp করুন।", true);
  }
});
