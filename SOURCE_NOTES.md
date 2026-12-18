# Sources and release boundaries

## Distributed through Hugging Face

This release contains the 49,728 synthetic utterances from the 16 conditions described in the ISCSLP 2026 camera-ready paper, the original prompt partition files, condition/family labels, measured audio metadata, checksums, and loading instructions. Paths inside archives are the original relative model directories, including historical spellings such as `Singnet2` and `Emilia_Singnet2`; `metadata/variants.json` maps these to the paper-facing names SingNet and Emilia+SingNet.

Model weights, third-party training corpora, reference/prompt recordings, source transcripts, and bona fide recordings are **not** redistributed in this package. Additional local experiments such as the F5-TTS SFT checkpoint series are not part of the paper's 16-condition corpus and are not included.

## Seed-TTS evaluation sources

The generation prompts and target examples originate from [Seed-TTS Eval](https://github.com/BytedanceSpeech/seed-tts-eval). Its upstream documentation identifies Common Voice and DiDiSpeech-2 as source corpora. Obtain the evaluation data from the official upstream links and check the applicable terms before using or redistributing it.

Keep the upstream files and their notices in a separate local directory. The original split lists in this release identify expected examples using `seedtts_en/<original_filename>.wav` and `seedtts_zh/<original_filename>.wav`.

For binary detection, map each sample ID to the **ground-truth target recording** in the upstream metadata, not automatically to the speaker-reference recording. The upstream meta format distinguishes the prompt audio from the ground-truth counterpart. Where the source package uses a different layout, create a local mapping from the original example ID to the correct target recording. Never substitute another recording merely to match the expected counts; report missing examples or version differences explicitly.

For WER or prompt-speaker similarity, use the upstream target text and prompt recording as defined by the Seed-TTS evaluation protocol. These source materials are not required for closed-set attribution of the synthetic files distributed here.

The GenTraceBench version uses 3,108 source IDs (1,088 English and 2,020 Chinese). Treat the exact split lists as the release inventory; different Seed-TTS downloads or informal upstream counts may not match it exactly.

## Model conditions and ancestry

Condition names describe the evaluated audio directories and paper comparisons. They do not provide new guarantees about checkpoint ancestry, training-data licensing, or output rights. In particular, an evaluation reference such as Vevo2 (Emilia) should not by itself be interpreted as proof that every other Vevo2 checkpoint was directly fine-tuned from that exact checkpoint. Generator weights and full training provenance are not included here.

## Licensing and access

The repository's existing CC-BY-4.0 metadata is retained. Access is manually approved. Approval is an access-control decision, not an exemption from applicable licenses, privacy/personality rights, or other third-party permissions. This release does not grant rights to upstream material that is not included.

The released audio is synthetic, but it is conditioned on real speaker references; anonymized filenames are not a claim that voice identity is irreversibly anonymized. Do not misrepresent a synthesized utterance as an authentic statement by a real speaker. Report suspected provenance or rights issues to the maintainers so the affected material can be reviewed.

## Scope and limitations

The corpus is controlled Chinese/English speech from five generator families. It is not a guarantee of generalization to arbitrary generators, telephone channels, noise, languages, or real-world attacks. The SingNet-only condition has substantially degraded synthesis quality in the paper, so its fingerprint changes should not be attributed solely to a change of training-data composition.

Exact historical verification trials and forensic model checkpoints are outside this data release. The public helpers facilitate loading and integrity checking; they are not a replacement implementation of every paper experiment.
