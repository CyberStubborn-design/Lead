import re
import io
import tempfile
from datetime import datetime

import pandas as pd
import streamlit as st

try:
    import extract_msg
except Exception:
    extract_msg = None


CSV_HEADERS = [
    "Referral", "Brand", "ReceivedDateTime", "FirstName", "LastName", "ContactTitle",
    "Email", "Company", "Address", "County", "City", "State", "ZipCode", "Country",
    "LeadSource1", "LeadSource2", "LeadSource3", "LeadSource4", "LeadComments",
    "PhoneSupplied", "PhSuppliedExtension", "PhoneResearched", "CSRName", "PDF",
    "DUNS", "WebAddress", "SIC", "NAICS", "noOfEmployees", "ParentName",
    "LineOfBusiness", "Linkedin_Title", "Linkedin_Link", "PQ", "Latitude",
    "Longitude", "DemoLead", "ScreenReason", "device", "about_me", "college_1",
    "college_1_degree", "college_1_start", "college_1_end", "college_2",
    "college_2_degree", "college_2_start", "college_2_end", "month_of_joining",
    "about_experience", "searched_on_google", "linkedin_city", "linkedin_state",
    "linkedin_country"
]


COMMON_TITLES = [
    "inside sales", "quote coordinator", "material estimator", "sr cust serv rep",
    "customer service", "responsable", "compras", "buyer", "purchasing",
    "sales", "estimator", "representative", "coordinator", "manager"
]

COMMENT_END_WORDS = [
    "thanks", "thank you", "regards", "best regards", "sincerely",
    "thank you!", "thanks,", "regards,"
]

IGNORE_CONTAINS = [
    "follow up", "completed on", "external e-mail", "this message was sent with high importance"
]


STATE_MAP = {
    "AL":"Alabama","AK":"Alaska","AZ":"Arizona","AR":"Arkansas","CA":"California","CO":"Colorado",
    "CT":"Connecticut","DE":"Delaware","FL":"Florida","GA":"Georgia","HI":"Hawaii","ID":"Idaho",
    "IL":"Illinois","IN":"Indiana","IA":"Iowa","KS":"Kansas","KY":"Kentucky","LA":"Louisiana",
    "ME":"Maine","MD":"Maryland","MA":"Massachusetts","MI":"Michigan","MN":"Minnesota",
    "MS":"Mississippi","MO":"Missouri","MT":"Montana","NE":"Nebraska","NV":"Nevada",
    "NH":"New Hampshire","NJ":"New Jersey","NM":"New Mexico","NY":"New York",
    "NC":"North Carolina","ND":"North Dakota","OH":"Ohio","OK":"Oklahoma","OR":"Oregon",
    "PA":"Pennsylvania","RI":"Rhode Island","SC":"South Carolina","SD":"South Dakota",
    "TN":"Tennessee","TX":"Texas","UT":"Utah","VT":"Vermont","VA":"Virginia",
    "WA":"Washington","WV":"West Virginia","WI":"Wisconsin","WY":"Wyoming"
}


def norm(text):
    text = text or ""
    text = text.replace("\r\n", "\n").replace("\r", "\n").replace("\xa0", " ")
    text = re.sub(r"[ \t]+", " ", text)
    lines = [x.strip() for x in text.split("\n")]
    return "\n".join([x for x in lines if x])


def get_email(text):
    text = text or ""
    m = re.search(r"<\s*([^<>\s]+@[^<>\s]+\.[A-Za-z]{2,})\s*>", text)
    if m:
        return m.group(1).strip()
    m = re.search(r"[\w.\-+]+@[\w.\-]+\.[A-Za-z]{2,}", text)
    return m.group(0).strip() if m else ""


def split_name(raw):
    raw = re.sub(r"<.*?>", "", raw or "").strip().strip('"')
    raw = re.sub(r"\s+", " ", raw)
    if not raw or "@" in raw:
        return "", ""
    parts = raw.split()
    return parts[0], " ".join(parts[1:])


def clean_header_sender(sender):
    sender = sender or ""
    name = re.sub(r"<.*?>", "", sender).strip().strip('"')
    email = get_email(sender)
    first, last = split_name(name)
    return first, last, email


def extract_sender(body, sender):
    body = body or ""
    # Forward/reply case: original customer appears in body.
    m = re.search(r"(?im)^From:\s*(.+)$", body)
    if m:
        raw = m.group(1).strip()
        email = get_email(raw)
        first, last = split_name(raw)
        if email or first:
            return first, last, email

    # Direct lead: use Outlook sender.
    return clean_header_sender(sender)


def subject_company(subject):
    s = re.sub(r"^(fw|fwd|re):\s*", "", subject or "", flags=re.I).strip()
    # RFQ Visioneering - LODE...
    m = re.search(r"\bRFQ\s+(.+?)(?:\s+-|\s+\||$)", s, re.I)
    if m:
        return m.group(1).strip()
    return ""


def remove_headers(lines):
    out = []
    for line in lines:
        low = line.lower()
        if any(x in low for x in IGNORE_CONTAINS):
            continue
        if low.startswith(("from:", "sent:", "date:", "to:", "cc:", "subject:")):
            continue
        out.append(line)
    return out


def is_comment_start(line):
    low = line.lower()
    return (
        low.startswith(("good morning", "good afternoon", "hello", "hi", "dear", "good day"))
        or "please" in low
        or "quote" in low
        or "rfq" in low
        or "qty" in low
        or "q'ty" in low
        or re.match(r"^\d+\s*(pcs|pc|each|ea|x|-)", low)
    )


def extract_comment_signature(body):
    lines = remove_headers(norm(body).split("\n"))

    # remove "add to interlynx" and similar routing notes before real lead text
    lines = [x for x in lines if "add to interlynx" not in x.lower()]

    start = 0
    for i, line in enumerate(lines):
        if is_comment_start(line):
            start = i
            break
    lines = lines[start:]

    end = None
    for i, line in enumerate(lines):
        low = line.lower().strip(" ,.!:")
        if low in [x.strip(" ,.!:") for x in COMMENT_END_WORDS]:
            end = i
            break

    if end is None:
        for i, line in enumerate(lines):
            low = line.lower()
            if re.search(r"\b(direct|corporate office|phone|tel|mobile|email|ph:|p:|c:|t:|f:)\b", low):
                end = max(i - 3, 0)
                break

    if end is None:
        comment = lines
        sig = []
    else:
        comment = lines[:end]
        sig = lines[end+1:]

    # keep RFQ table-like lines, remove signature leftovers
    comment = [
        x for x in comment
        if not re.search(r"@|www\.|https?://|unsubscribe|confidentiality notice", x, re.I)
    ]
    return "\n".join(comment).strip(), "\n".join(sig).strip()


def extract_phone(text):
    text = text or ""
    # prefer direct/main labels
    patterns = [
        r"(?:Direct|D|Phone|Tel|Mobile|Ph|P|C|T):?\s*(\+?\d[\d\s().-]{7,}\d(?:\s*Ext\.?\s*\d+)?)",
        r"\b(\+?\d{1,3}?[\s.-]?\(?\d{3}\)?[\s.-]?\d{3}[\s.-]?\d{4}(?:\s*Ext\.?\s*\d+)?)\b",
        r"\b(\d{10,})\b"
    ]
    for pat in patterns:
        m = re.search(pat, text, re.I)
        if m:
            return re.sub(r"\s+", " ", m.group(1)).strip()
    return ""


def extract_ext(phone):
    m = re.search(r"ext\.?\s*(\d+)", phone or "", re.I)
    return m.group(1) if m else ""


def extract_website(text):
    for c in re.findall(r"\b(?:https?://)?(?:www\.)?[A-Za-z0-9-]+\.[A-Za-z]{2,}(?:/[^\s|]*)?", text or ""):
        if "@" not in c:
            return c.rstrip(".,;")
    return ""


def parse_address(lines):
    address = city = state = zipcode = country = ""
    for i, line in enumerate(lines):
        l = line.strip(" |")
        if re.search(r"\b(street|st\.?|ave\.?|avenue|rd\.?|road|dr\.?|drive|blvd|ct\.?|court|suite|ste|union bower|galicia|north)\b", l, re.I):
            address = l
            next_line = lines[i+1].strip(" |") if i + 1 < len(lines) else ""

            # Irving, TX 75061
            m = re.search(r"(.+?),\s*([A-Z]{2}|[A-Za-z ]+)\s+(USA|United States|US)?\s*(\d{5}(?:-\d{4})?)?", next_line, re.I)
            if m:
                city = m.group(1).strip()
                st = m.group(2).strip()
                state = STATE_MAP.get(st.upper(), st)
                country = (m.group(3) or "USA").strip()
                zipcode = (m.group(4) or "").strip()
            else:
                # BIRMINGHAM, AL 35203
                m = re.search(r"(.+?),?\s+([A-Z]{2})\s+(\d{5}(?:-\d{4})?)", next_line)
                if m:
                    city = m.group(1).title()
                    state = STATE_MAP.get(m.group(2), m.group(2))
                    zipcode = m.group(3)
                    country = "USA"
                elif "mexico" in next_line.lower() or "méxico" in next_line.lower():
                    country = "Mexico"
            break
    return address, city, state, zipcode, country


def company_from_email(email):
    domain = (email or "").split("@")[-1].lower()
    mapping = {
        "newgenproducts.com": "New Gen Products",
        "livhaven.com": "Livingston & Haven",
        "redlogistics.com": "Red Logistics Trading, Inc.",
        "motion.com": "Motion",
        "coffsa.com": "Comercializadora Offshore",
        "vistool.com": "Visioneering",
    }
    return mapping.get(domain, "")


def extract_signature_fields(signature, subject, email, first, last):
    lines = norm(signature).split("\n") if signature else []
    full_name = (first + " " + last).strip().lower()

    company = ""
    title = ""
    address = city = state = zipcode = country = ""

    for i, line in enumerate(lines):
        low = line.lower()

        # title after name
        if full_name and full_name in low:
            after_dash = re.search(r"-\s*(.+)$", line)
            if after_dash and any(t in after_dash.group(1).lower() for t in COMMON_TITLES):
                title = after_dash.group(1).strip()
            elif i + 1 < len(lines):
                nxt = lines[i + 1].strip()
                if any(t in nxt.lower() for t in COMMON_TITLES):
                    title = nxt

        # company known patterns
        if "new gen products" in low:
            company = "New Gen Products"
        elif "livingston" in low and "haven" in low:
            company = "Livingston & Haven"
        elif "red logistics" in low:
            company = "Red Logistics Trading, Inc."
        elif "motion" == low.strip() or "motion.com" in low:
            company = "Motion"
        elif "offshore" in low and "comercializadora" in low:
            company = "Comercializadora Offshore"
        elif "visioneering" in low:
            company = "Visioneering"

    if not company:
        company = subject_company(subject) or company_from_email(email)

    if not title:
        for line in lines:
            if any(t in line.lower() for t in COMMON_TITLES):
                title = line.strip()
                break

    phone = extract_phone(signature)
    ext = extract_ext(phone)
    website = extract_website(signature)
    address, city, state, zipcode, country = parse_address(lines)

    return {
        "Company": company,
        "ContactTitle": title,
        "PhoneSupplied": phone,
        "PhSuppliedExtension": ext,
        "WebAddress": website,
        "Address": address,
        "City": city,
        "State": state,
        "ZipCode": zipcode,
        "Country": country,
    }


def get_attachments(msg):
    names = []
    try:
        for att in msg.attachments:
            name = getattr(att, "longFilename", None) or getattr(att, "shortFilename", None) or ""
            if name:
                names.append(name)
    except Exception:
        pass
    return "; ".join(names)


def parse_msg(uploaded_file):
    if extract_msg is None:
        raise RuntimeError("extract-msg package is missing. Check requirements.txt.")

    with tempfile.NamedTemporaryFile(delete=False, suffix=".msg") as tmp:
        tmp.write(uploaded_file.getvalue())
        path = tmp.name

    msg = extract_msg.Message(path)
    subject = msg.subject or uploaded_file.name
    sender = msg.sender or ""
    body = msg.body or ""
    date = str(msg.date or "")

    first, last, email = extract_sender(body, sender)
    comments, signature = extract_comment_signature(body)
    sig = extract_signature_fields(signature, subject, email, first, last)

    row = {h: "" for h in CSV_HEADERS}
    row.update({
        "Referral": "Email",
        "ReceivedDateTime": date,
        "FirstName": first,
        "LastName": last,
        "ContactTitle": sig["ContactTitle"],
        "Email": email,
        "Company": sig["Company"],
        "Address": sig["Address"],
        "City": sig["City"],
        "State": sig["State"],
        "ZipCode": sig["ZipCode"],
        "Country": sig["Country"],
        "LeadSource1": "Email",
        "LeadComments": comments,
        "PhoneSupplied": sig["PhoneSupplied"],
        "PhSuppliedExtension": sig["PhSuppliedExtension"],
        "CSRName": re.sub(r"<.*?>", "", sender).strip(),
        "PDF": get_attachments(msg),
        "WebAddress": sig["WebAddress"],
    })
    return row


def make_excel_bytes(df):
    output = io.BytesIO()
    with pd.ExcelWriter(output, engine="openpyxl") as writer:
        df.to_excel(writer, index=False, sheet_name="Leads")
    output.seek(0)
    return output.getvalue()


st.set_page_config(page_title="MSG Lead Extractor v12", layout="wide")
st.title("MSG Lead Extractor")
st.success("VERSION v12 EXCEL FETCH - improved for multiple RFQ screenshot formats")

uploaded_files = st.file_uploader(
    "Upload MSG files",
    type=["msg"],
    accept_multiple_files=True
)

if uploaded_files:
    rows = []
    for f in uploaded_files:
        try:
            rows.append(parse_msg(f))
        except Exception as e:
            row = {h: "" for h in CSV_HEADERS}
            row["Referral"] = "Email"
            row["LeadComments"] = f"ERROR reading {f.name}: {e}"
            rows.append(row)

    df = pd.DataFrame(rows, columns=CSV_HEADERS)

    st.subheader("Preview and edit before download")
    edited_df = st.data_editor(df, use_container_width=True, num_rows="dynamic")

    excel_data = make_excel_bytes(edited_df)
    csv_data = edited_df.to_csv(index=False).encode("utf-8-sig")

    col1, col2 = st.columns(2)
    with col1:
        st.download_button(
            "Download Excel",
            data=excel_data,
            file_name=f"lead_output_{datetime.now().strftime('%Y%m%d_%H%M')}.xlsx",
            mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
            key="download_excel_v12"
        )
    with col2:
        st.download_button(
            "Download CSV",
            data=csv_data,
            file_name=f"lead_output_{datetime.now().strftime('%Y%m%d_%H%M')}.csv",
            mime="text/csv",
            key="download_csv_v12"
        )
else:
    st.info("Upload one or more .msg files to begin.")
