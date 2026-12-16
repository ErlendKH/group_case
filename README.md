# Group Case

The below is an initial draft. Scope and exact tech stack are still subject to
change.

## Objective

Create a music recommendation app with the following basic usage:
1. User specifies an initial song, `Song1`
2. App shows `Song1`
3. User requests a "darker" song
4. App shows `Song2`, a song similar to `Song1` but "darker"
5. User requests a "slower" song
6. App shows `Song3`, a song similar to `Song2` but "slower"
7. ...

### Implementation Details

- Frontend stack:
  - C#/.NET
  - Blazor web app
    - Tentatively packaged into a native-like cross-platform app
- Backend stack:
  - C#/.NET
  - ASP<span>.</span>NET Core <!-- <span> to prevent hyperlink formatting -->
  - Multimodal text-audio model
  - LLM for interpreting natural language nudges
  - Database for embeddings and metadata
  - App and models hosted on Azure/Foundry
    - Tentatively including scaffolding for local or non-Azure hosts
- Songs
  - Songs sourced from [laion/laion-audio-xl]/[laion/laion-audio-xl-embeddings]
  - Backend stores per-song embeddings and metadata
- "Nudges" ("darker", "slower" etc.):
  - Specified in natural language or using built-in buttons/sliders
  - At each step (pseudocode):
    ```py
    # button/slider lookup, or structured LLM output if natural language input
    nudge = parse_nudge(nudge_input)

    embedding = current_song.embedding
    tempo = None
    if nudge.semantic:
        embedding = nudge_semantic(embedding, nudge.semantic)
    if nudge.tempo:
        tempo = nudge_tempo(current_song.tempo, nudge.tempo)
    if ...:
        ...

    next_song = songs.nearest(embedding, tempo)
    songs.drop(next_song)
    ```

### Feature Priorities

#### Must have:
- Choose a starting song from an indexed catalogue based on
  [laion/laion-audio-xl]/[laion/laion-audio-xl-embeddings]
- Nudge the current song using buttons and get a similar song
- Play the song in the app

#### Should have:
- Natural language as nudge input
- Nudge history
- Unit tests
- CI with GitHub Actions

#### Nice to have:
- Sliders as nudge input
- Native-like cross-platform app
- Local or non-Azure hosts
- CD with GitHub Actions


[laion/laion-audio-xl]: https://huggingface.co/datasets/laion/laion-audio-xl
[laion/laion-audio-xl-embeddings]: https://huggingface.co/datasets/laion/laion-audio-xl-embeddings
