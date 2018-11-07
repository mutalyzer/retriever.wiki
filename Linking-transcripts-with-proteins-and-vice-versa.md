# Transcript to Protein

Let's assume that we are looking for the protein link of the `NM_003002.3`
transcript.

1. We start by using the [esearch](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=NM_003002.3) utility with:
  - `db=nucleotide`
  - `term=NM_003002.3`

The result is:

    <eSearchResult>
      <Count>1</Count>
      <RetMax>1</RetMax>
      <RetStart>0</RetStart>
      <IdList>
        <Id>452405284</Id>
      </IdList>
    <TranslationSet/>
    <QueryTranslation/>
    </eSearchResult>

From `IdList -> ID` we get the NCBI internal transcript id as `452405284`.

2. We use this transcript id in the [elink](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/elink.fcgi?dbfrom=nucleotide&db=protein&id=452405284) utility:
- `id=452405284`
- `dbfrom=nucleotide`
- `db=protein`

The result is:

    <eLinkResult>
      <LinkSet>
        <DbFrom>nuccore</DbFrom>
        <IdList>
          <Id>452405284</Id>
        </IdList>
        <LinkSetDb>
          <DbTo>protein</DbTo>
          <LinkName>nuccore_protein</LinkName>
          <Link>
            <Id>4506865</Id>
          </Link>
        </LinkSetDb>
      </LinkSet>
    </eLinkResult>

From `LinkSet -> LinkSetDb -> Link -> Id` we get the NCBI internal protein id as `4506865`.

3. We use this in [efetch](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=protein&id=4506865&rettype=acc&retmode=text) with:
- `id=4506865`
- `db=protein`
- `rettype=acc`
- `retmode=text`

We get a file that contains the accession and the version of the protein: `NP_002993.1`

Note that it's also possible to employ the [esummary](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=protein&id=4506865) utility in this stepm with:
- `id=4506865`
- `db=protein`

Getting the following result:

    <eSummaryResult>
      <DocSum>
        <Id>4506865</Id>
        <Item Name="Caption" Type="String">NP_002993</Item>
        <Item Name="Title" Type="String">succinate dehydrogenase [ubiquinone] cytochrome b small subunit, mitochondrial isoform a precursor [Homo sapiens]</Item>
        <Item Name="Extra" Type="String">gi|4506865|ref|NP_002993.1|[4506865]</Item><Item Name="Gi" Type="Integer">4506865</Item>
        <Item Name="CreateDate" Type="String">1999/03/19</Item>
        <Item Name="UpdateDate" Type="String">2018/10/20</Item>
        <Item Name="Flags" Type="Integer">512</Item>
        <Item Name="TaxId" Type="Integer">9606</Item>
        <Item Name="Length" Type="Integer">159</Item>
        <Item Name="Status" Type="String">live</Item>
        <Item Name="ReplacedBy" Type="String"/>
        <Item Name="Comment" Type="String">  </Item>
        <Item Name="AccessionVersion" Type="String">NP_002993.1</Item>
      </DocSum>
    </eSummaryResult>

# Protein to Transcript
When looking for the transcript link of a protein the process is similar.

1. We start by using the [esearch](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=protein&term=NP_056492.1) utility with:
  - `db=protein`
  - `term=NP_056492.1`

The result is:

    <eSearchResult>
      <Count>1</Count>
      <RetMax>1</RetMax>
      <RetStart>0</RetStart>
      <IdList>
        <Id>7661670</Id>
      </IdList>
      <TranslationSet/>
      <QueryTranslation/>
    </eSearchResult>

From `IdList -> ID` we get the NCBI internal transcript id as `7661670`.

2. We use this transcript id in the [elink](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/elink.fcgi?dbfrom=protein&db=nucleotide&id=7661670) utility:
- `id=7661670`
- `dbfrom=protein`
- `db=nucleotide`

The result is:

# Additional notes
- When only an accession is supplied then the most recent version is considered by default ([example](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=NM_003002)).
