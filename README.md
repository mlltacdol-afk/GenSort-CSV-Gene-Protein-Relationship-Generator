# GenSort-CSV-Gene-Protein-Relationship-Generator

import re
from pathlib import Path

import pandas as pd
import streamlit as st

KNOWLEDGE_BASE = [
    ("EGFR", "KRAS", "stimulation", "Core Driver"),
    ("EGFR", "STAT3", "stimulation", "Survival"),
    ("EGFR", "CCND1", "stimulation", "Cell Cycle"),
    ("EGFR", "MYC", "stimulation", "Core Driver"),
    ("EGFR", "PIK3CA", "stimulation", "Survival"),
    ("EGFR", "BCL2", "stimulation", "Survival"),
    ("EGFR", "CDK4", "stimulation", "Cell Cycle"),
    ("KRAS", "MYC", "stimulation", "Core Driver"),
    ("KRAS", "STAT3", "stimulation", "Survival"),
    ("KRAS", "PIK3CA", "stimulation", "Survival"),
    ("KRAS", "TP53", "inhibition", "Apoptosis"),
    ("KRAS", "BCL2", "stimulation", "Survival"),
    ("KRAS", "EGFR", "stimulation", "Core Driver"),
    ("MYC", "CCND1", "stimulation", "Cell Cycle"),
    ("MYC", "CDK4", "stimulation", "Cell Cycle"),
    ("MYC", "BCL2", "inhibition", "Apoptosis"),
    ("MYC", "BIRC5", "stimulation", "Apoptosis"),
    ("MYC", "TP53", "stimulation", "Apoptosis"),
    ("MYC", "CDKN2A", "stimulation", "Cell Cycle"),
    ("MYC", "EGFR", "inhibition", "Core Driver"),
    ("STAT3", "BCL2", "stimulation", "Survival"),
    ("STAT3", "MYC", "stimulation", "Core Driver"),
    ("STAT3", "CCND1", "stimulation", "Cell Cycle"),
    ("STAT3", "BIRC5", "stimulation", "Apoptosis"),
    ("STAT3", "TP53", "inhibition", "Apoptosis"),
    ("STAT3", "EGFR", "stimulation", "Core Driver"),
    ("STAT3", "CDK4", "stimulation", "Cell Cycle"),
    ("TP53", "BCL2", "inhibition", "Apoptosis"),
    ("BCL2", "TP53", "inhibition", "Apoptosis"),
    ("TP53", "EGFR", "stimulation", "Core Driver"),
    ("TP53", "CDK4", "inhibition", "Cell Cycle"),
    ("TP53", "MYC", "inhibition", "Apoptosis"),
    ("TP53", "STAT3", "inhibition", "Survival"),
    ("TP53", "CDKN2A", "stimulation", "Cell Cycle"),
    ("TP53", "MDM2", "stimulation", "Apoptosis"),
    ("CDKN2A", "CDK4", "inhibition", "Cell Cycle"),
    ("CDKN2A", "MYC", "inhibition", "Core Driver"),
    ("CDKN2A", "TP53", "stimulation", "Apoptosis"),
    ("CDKN2A", "STAT3", "inhibition", "Survival"),
    ("CDK4", "MYC", "stimulation", "Cell Cycle"),
    ("CDK4", "STAT3", "stimulation", "Survival"),
    ("CCND1", "CDK4", "binds", "Cell Cycle"),
    ("PIK3CA", "AKT1", "stimulation", "Survival"),
    ("AKT1", "MTOR", "stimulation", "Metabolic"),
    ("AKT1", "STAT3", "stimulation", "Survival"),
    ("AKT1", "MYC", "stimulation", "Core Driver"),
    ("AKT1", "MDM2", "stimulation", "Apoptosis"),
    ("MDM2", "TP53", "inhibition", "Apoptosis"),
    ("STK11", "MTOR", "inhibition", "Metabolic"),
    ("STK11", "TP53", "stimulation", "Apoptosis"),
    ("KEAP1", "NFE2L2", "inhibition", "Metabolic"),
    ("NFE2L2", "ABCB1", "stimulation", "Chemoresistance"),
    ("MET", "AKT1", "stimulation", "Chemoresistance"),
    ("MET", "STAT3", "stimulation", "Chemoresistance"),
    ("AXL", "AKT1", "stimulation", "Chemoresistance"),
    ("AKT1", "ERCC1", "stimulation", "Chemoresistance"),
    ("AKT1", "BRCA1", "stimulation", "Chemoresistance"),
    ("TGFB1", "SMAD2", "stimulation", "EMT"),
    ("SMAD2", "SNAI1", "stimulation", "EMT"),
    ("SMAD2", "ZEB1", "stimulation", "EMT"),
    ("SNAI1", "VIM", "stimulation", "EMT"),
    ("ZEB1", "VIM", "stimulation", "EMT"),
    ("CTNNB1", "MYC", "stimulation", "EMT"),
    ("CTNNB1", "CCND1", "stimulation", "Cell Cycle"),
    ("CTNNB1", "EGFR", "binds", "EMT"),
    ("CTNNB1", "BCL2", "stimulation", "Survival"),
    ("CTNNB1", "ABCB1", "stimulation", "Chemoresistance"),
    ("CTNNB1", "SNAI1", "stimulation", "EMT"),
]

KB_DF = pd.DataFrame(
    KNOWLEDGE_BASE, columns=["source", "target", "interaction", "module"]
)
VALID_GENES = sorted(set(KB_DF["source"]).union(set(KB_DF["target"])))


def parse_genes(raw_text: str) -> list[str]:
    tokens = re.split(r"[\s,;]+", raw_text.strip())
    return list(dict.fromkeys(tok.strip().upper() for tok in tokens if tok.strip()))


st.set_page_config(page_title="GeneSort CSV (v2.2)", layout="centered")
st.title("GeneSort CSV (v2.2) — Offline Relationship Generator")
st.caption(
    f"Offline A549 knowledge base: {len(VALID_GENES)} genes and {len(KB_DF)} directed interactions."
)

raw_input = st.text_area(
    "List protein/gene symbols (one per line, or separated by commas/spaces):",
    value="EGFR\nKRAS\nSTAT3\nBCL2\nTP53\nMYC\nCDKN2A\nCDK4",
    height=150,
)

if st.button("Generate & Auto-Save CSV", type="primary"):
    genes = parse_genes(raw_input)
    unknown = [g for g in genes if g not in VALID_GENES]
    matched = KB_DF[
        KB_DF["source"].isin(genes) & KB_DF["target"].isin(genes)
    ].reset_index(drop=True)

    if matched.empty:
        st.warning("No relationships found in the offline knowledge base for those genes.")
    else:
        downloads = Path.home() / "Downloads"
        out_dir = downloads if downloads.is_dir() else Path.cwd()
        out_path = out_dir / "cytoscape_expanded_network.csv"
        matched.to_csv(out_path, index=False, encoding="utf-8")

        st.success(
            f"Found {len(matched)} directed connections across {len(genes)} listed genes. Auto-saved to: {out_path}"
        )
        st.dataframe(matched, use_container_width=True)
        st.download_button(
            label="Download CSV Copy",
            data=matched.to_csv(index=False).encode("utf-8"),
            file_name="cytoscape_expanded_network.csv",
            mime="text/csv",
        )

    if unknown:
        st.info(f"Ignored (not in offline knowledge base): {', '.join(unknown)}")
