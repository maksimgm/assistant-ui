## aui-perf nightly record

_2 points · 2026-12-30T12:07:32.916Z to 2026-12-31T12:35:58.264Z · latest runner: INTEL(R) XEON(R) PLATINUM 8573C · Node v26.15.1_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 555.26µs |  |  | 555.26µs | 720.78µs | 2 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 891.04µs |  |  | 891.04µs | 1.115ms | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 16.97µs |  |  | 16.97µs | 22.93µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 171.31µs |  |  | 171.31µs | 244.98µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 2.701ms |  |  | 2.701ms | 3.746ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 76.26µs |  |  | 76.26µs | 106.98µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 675.56µs |  |  | 675.56µs | 939.93µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 2.613ms |  |  | 2.613ms | 3.734ms | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.51µs |  |  | 6.51µs | 8.13µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 54.32µs |  |  | 54.32µs | 72.69µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 210.77µs |  |  | 210.77µs | 290.70µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 79.61µs |  |  | 79.61µs | 145.28µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 45.48µs |  |  | 45.48µs | 101.29µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 47.77µs |  |  | 47.77µs | 93.41µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 281.28µs |  |  | 281.28µs | 348.78µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 64.49µs |  |  | 64.49µs | 71.60µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 555.87µs |  |  | 555.87µs | 772.20µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 8.58µs |  |  | 8.58µs | 10.53µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 66.22µs |  |  | 66.22µs | 86.26µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 485.25µs |  |  | 485.25µs | 668.90µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.974ms |  |  | 3.974ms | 5.245ms | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 15.481ms |  |  | 15.481ms | 20.707ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.312ms |  |  | 2.312ms | 3.004ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 61.837ms |  |  | 61.837ms | 86.617ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 10.670ms |  |  | 10.670ms | 13.301ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 190.12µs |  |  | 190.12µs | 259.19µs | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.776ms |  |  | 1.776ms | 2.454ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.277ms |  |  | 7.277ms | 9.783ms | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 231.10µs |  |  | 231.10µs | 278.89µs | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.425ms |  |  | 2.410ms | 2.425ms | 2 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 61.77µs |  |  | 61.77µs | 74.73µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 587.31µs |  |  | 587.31µs | 758.89µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.080ms |  |  | 3.080ms | 3.972ms | 2 |
| external-message-conversion › core: external message tool results › 100 matches | 97.51µs |  |  | 97.51µs | 118.34µs | 2 |
| external-message-conversion › core: external message tool results › 1000 matches | 965.89µs |  |  | 965.89µs | 1.228ms | 2 |
| external-message-conversion › core: external message tool results › 5000 matches | 5.084ms |  |  | 5.084ms | 6.323ms | 2 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 53.05µs |  |  | 53.05µs | 67.37µs | 2 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 514.33µs |  |  | 514.33µs | 669.86µs | 2 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.769ms |  |  | 2.769ms | 3.459ms | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.21µs |  |  | 0.21µs | 0.28µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.36µs |  |  | 0.36µs | 0.49µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.90µs |  |  | 1.90µs | 2.51µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.76µs |  |  | 0.76µs | 0.98µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 5.12µs |  |  | 5.12µs | 6.56µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 48.76µs |  |  | 48.76µs | 61.94µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 138.28µs |  |  | 138.28µs | 148.12µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 800.46µs |  |  | 800.46µs | 846.83µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 quoted display openers closed after the quote | 544.44µs |  |  | 544.44µs | 699.07µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 unclosed display opener lines | 214.29µs |  |  | 214.29µs | 293.15µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.843ms |  |  | 1.843ms | 2.071ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 198.14µs |  |  | 198.14µs | 206.40µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.426ms |  |  | 2.426ms | 2.761ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 unclosed inline openers on one line | 392.58µs |  |  | 392.58µs | 468.54µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 349.07µs |  |  | 349.07µs | 433.52µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 454.72µs |  |  | 454.72µs | 539.44µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 quoted display openers closed after the quote | 3.497ms |  |  | 3.497ms | 4.179ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 unclosed display opener lines | 1.142ms |  |  | 1.142ms | 1.507ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.160ms |  |  | 7.160ms | 7.181ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 897.04µs |  |  | 897.04µs | 932.66µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 18.029ms |  |  | 18.029ms | 24.386ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 unclosed inline openers on one line | 1.230ms |  |  | 1.230ms | 1.434ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.911ms |  |  | 2.911ms | 3.656ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.141ms |  |  | 2.141ms | 2.583ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.795ms |  |  | 2.795ms | 3.152ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.934ms |  |  | 2.934ms | 3.313ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 18.502ms |  |  | 18.502ms | 21.143ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 19.819ms |  |  | 19.819ms | 22.433ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.630ms |  |  | 1.630ms | 1.669ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.935ms |  |  | 2.935ms | 3.272ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 8.958ms |  |  | 8.958ms | 10.367ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.782ms |  |  | 1.782ms | 1.856ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.570ms |  |  | 2.570ms | 2.976ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 7.700ms |  |  | 7.700ms | 8.854ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 260.69µs |  |  | 260.69µs | 316.94µs | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.257ms |  |  | 2.257ms | 2.813ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 237.765ms |  |  | 237.765ms | 302.920ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.887ms |  |  | 10.887ms | 12.714ms | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.75µs |  |  | 1.75µs | 2.29µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 6.26µs |  |  | 6.26µs | 8.91µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 31.46µs |  |  | 31.46µs | 37.13µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.55µs |  |  | 6.44µs | 6.55µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 18.63µs |  |  | 18.63µs | 22.08µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 61.10µs |  |  | 61.10µs | 62.42µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 208.80µs |  |  | 208.80µs | 258.61µs | 2 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 100 selectors | 68.04µs |  |  | 68.04µs | 131.92µs | 2 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 1000 selectors | 234.89µs |  |  | 234.89µs | 269.18µs | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 5.382ms |  |  | 5.382ms | 7.164ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 25.772ms |  |  | 25.772ms | 44.550ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 327.079ms |  |  | 327.079ms | 474.919ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 429.49µs |  |  | 429.49µs | 689.47µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 713.61µs |  |  | 713.61µs | 874.37µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.424ms |  |  | 2.388ms | 2.424ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 487.29µs |  |  | 487.29µs | 655.39µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.296ms |  |  | 1.296ms | 1.377ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.159ms |  |  | 9.159ms | 11.059ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 394.47µs |  |  | 394.47µs | 601.27µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 892.55µs |  |  | 892.55µs | 1.040ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.379ms |  |  | 5.379ms | 6.608ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 188.59µs |  |  | 188.59µs | 349.98µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 306.78µs |  |  | 306.78µs | 438.68µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.772ms |  |  | 1.687ms | 1.772ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 18.50µs |  |  | 18.50µs | 38.98µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 32.24µs |  |  | 32.24µs | 53.74µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 241.91µs |  |  | 241.91µs | 288.39µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 657.91µs |  |  | 657.91µs | 784.20µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 991.60µs |  |  | 991.60µs | 1.053ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.724ms |  |  | 5.724ms | 7.552ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 128.60µs |  |  | 128.60µs | 148.34µs | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.155ms |  |  | 1.155ms | 1.293ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 579.36µs |  |  | 579.36µs | 646.88µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 213.76µs |  |  | 213.76µs | 271.98µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.962ms |  |  | 1.962ms | 2.349ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 984.61µs |  |  | 984.61µs | 1.202ms | 2 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 285.19µs |  |  | 285.19µs | 365.25µs | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 15.707ms |  |  | 15.707ms | 19.913ms | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 341.670ms |  |  | 341.670ms | 421.083ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 158.12µs |  |  | 158.12µs | 212.43µs | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.268ms |  |  | 1.268ms | 1.653ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 656.91µs |  |  | 656.91µs | 850.85µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 181.37µs |  |  | 181.37µs | 212.25µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 860.82µs |  |  | 860.82µs | 1.003ms | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 201.72µs |  |  | 201.72µs | 236.63µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 953.56µs |  |  | 953.56µs | 1.070ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.806ms |  |  | 2.806ms | 4.377ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.876ms |  |  | 2.876ms | 4.353ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.807ms |  |  | 2.807ms | 4.267ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.062ms |  |  | 3.062ms | 3.895ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.787ms |  |  | 1.787ms | 3.411ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.715ms |  |  | 2.715ms | 3.361ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.668ms |  |  | 2.668ms | 3.288ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 199.64µs |  |  | 199.64µs | 353.77µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 109.43µs |  |  | 109.43µs | 161.97µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.419ms |  |  | 1.419ms | 1.728ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.183ms |  |  | 2.183ms | 2.475ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.739ms |  |  | 2.739ms | 3.197ms | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 35.58µs |  |  | 35.58µs | 54.69µs | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 38.29µs |  |  | 38.29µs | 52.92µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 67.02µs |  |  | 67.02µs | 69.16µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.190ms |  |  | 1.190ms | 1.482ms | 2 |

informational; points come from different runners of the same class, so read trends, not single deltas.
