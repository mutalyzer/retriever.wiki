# Via multiple NCBI Entrez calls 

## Transcript to Protein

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

From `LinkSet -> LinkSetDb` for which `LinkName` is `nuccore_protein` we get
the `Link -> Id` that is the NCBI internal transcript id as `4506865`.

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

## Protein to Transcript
When looking for the transcript link of a protein the process is similar.

1. We start by using the [esearch](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=protein&term=NP_002993.1) utility with:
  - `db=protein`
  - `term=NP_002993.1`

The result is:

    <eSearchResult>
      <Count>1</Count>
      <RetMax>1</RetMax>
      <RetStart>0</RetStart>
      <IdList>
        <Id>4506865</Id>
      </IdList>
      <TranslationSet/>
      <QueryTranslation/>
    </eSearchResult>

From `IdList -> ID` we get the NCBI internal transcript id as `4506865`.

2. We use this transcript id in the [elink](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/elink.fcgi?dbfrom=protein&db=nucleotide&id=4506865) utility:
- `id=4506865`
- `dbfrom=protein`
- `db=nucleotide`

The result is:

    <eLinkResult>
      <LinkSet>
        <DbFrom>protein</DbFrom>
        <IdList>
          <Id>4506865</Id>    
        </IdList>
        <LinkSetDb>
          <DbTo>nuccore</DbTo>
          <LinkName>protein_nuccore</LinkName>
          <Link>
            <Id>1018191682</Id>
          </Link>
          <Link>
            </Link>
          <Link>
            <Id>452415518</Id>
          </Link>
          <Link>
            <Id>452405284</Id>
          </Link>
        </LinkSetDb>
        <LinkSetDb>
          <DbTo>nuccore</DbTo>
          <LinkName>protein_nuccore_mgc_refseq</LinkName>
          <Link>
            <Id>48735311</Id>
          </Link>
          <Link>
            <Id>48734961</Id>
          </Link>
          <Link>
            <Id>47682402</Id>
          </Link>
          <Link>
            <Id>18490203</Id>
          </Link>
          <Link>
            <Id>16359050</Id>
          </Link>
          <Link>
            <Id>16306997</Id>
          </Link>
          <Link>
            <Id>15929518</Id>
          </Link>
          <Link>
            <Id>15214938</Id>
          </Link>
          <Link>
            <Id>13528941</Id>
          </Link>
        </LinkSetDb>
        <LinkSetDb>
          <DbTo>nuccore</DbTo>
          <LinkName>protein_nuccore_mrna</LinkName>
          <Link>
            <Id>452405284</Id>
          </Link>
        </LinkSetDb>
      </LinkSet>
    </eLinkResult>

From `LinkSet -> LinkSetDb` for which `LinkName` is `protein_nuccore_mrna`
we get the `Link -> Id` that is the NCBI internal transcript id as `452405284`.

3. We use this in [efetch](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&id=452405284&rettype=acc&retmode=text) with:
- `id=452405284`
- `db=nucleotide`
- `rettype=acc`
- `retmode=text`

We get a file that contains the accession and the version of the protein: `NM_003002.3`

This can be accomplished (as in step 3 of Transcript to Protein above) using `esummary`.

## Additional notes
- When only an accession is supplied then the most recent version is considered by default ([example](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=NM_003002)).
- This method fails for some transcripts/proteins, e.g., for `NM_003002.2` we get with [step 1](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=NM_003002.2)
the transcript id as `222352156` but there is no `LinkSetDb` in [step 2](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/elink.fcgi?dbfrom=nucleotide&db=protein&id=222352156). See next method.

# Via file fetch
