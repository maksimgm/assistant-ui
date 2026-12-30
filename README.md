## aui-perf nightly record

_1 points · 2026-12-30T12:07:32.916Z to 2026-12-30T12:07:32.916Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.15.1_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 720.78µs |  |  | 720.78µs | 720.78µs | 1 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.115ms |  |  | 1.115ms | 1.115ms | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 22.93µs |  |  | 22.93µs | 22.93µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 244.98µs |  |  | 244.98µs | 244.98µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 3.746ms |  |  | 3.746ms | 3.746ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 106.98µs |  |  | 106.98µs | 106.98µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 939.93µs |  |  | 939.93µs | 939.93µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 3.734ms |  |  | 3.734ms | 3.734ms | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.13µs |  |  | 8.13µs | 8.13µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 72.69µs |  |  | 72.69µs | 72.69µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 290.70µs |  |  | 290.70µs | 290.70µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 145.28µs |  |  | 145.28µs | 145.28µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 101.29µs |  |  | 101.29µs | 101.29µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 93.41µs |  |  | 93.41µs | 93.41µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 348.78µs |  |  | 348.78µs | 348.78µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 71.60µs |  |  | 71.60µs | 71.60µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 772.20µs |  |  | 772.20µs | 772.20µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.53µs |  |  | 10.53µs | 10.53µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 86.26µs |  |  | 86.26µs | 86.26µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 668.90µs |  |  | 668.90µs | 668.90µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.245ms |  |  | 5.245ms | 5.245ms | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 20.707ms |  |  | 20.707ms | 20.707ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.004ms |  |  | 3.004ms | 3.004ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 86.617ms |  |  | 86.617ms | 86.617ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 13.301ms |  |  | 13.301ms | 13.301ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 259.19µs |  |  | 259.19µs | 259.19µs | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.454ms |  |  | 2.454ms | 2.454ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 9.783ms |  |  | 9.783ms | 9.783ms | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 278.89µs |  |  | 278.89µs | 278.89µs | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.410ms |  |  | 2.410ms | 2.410ms | 1 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 74.73µs |  |  | 74.73µs | 74.73µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 758.89µs |  |  | 758.89µs | 758.89µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.972ms |  |  | 3.972ms | 3.972ms | 1 |
| external-message-conversion › core: external message tool results › 100 matches | 118.34µs |  |  | 118.34µs | 118.34µs | 1 |
| external-message-conversion › core: external message tool results › 1000 matches | 1.228ms |  |  | 1.228ms | 1.228ms | 1 |
| external-message-conversion › core: external message tool results › 5000 matches | 6.323ms |  |  | 6.323ms | 6.323ms | 1 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 67.37µs |  |  | 67.37µs | 67.37µs | 1 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 669.86µs |  |  | 669.86µs | 669.86µs | 1 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 3.459ms |  |  | 3.459ms | 3.459ms | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs |  |  | 0.28µs | 0.28µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.49µs |  |  | 0.49µs | 0.49µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.51µs |  |  | 2.51µs | 2.51µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.98µs |  |  | 0.98µs | 0.98µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 6.56µs |  |  | 6.56µs | 6.56µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 61.94µs |  |  | 61.94µs | 61.94µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 148.12µs |  |  | 148.12µs | 148.12µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 846.83µs |  |  | 846.83µs | 846.83µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 quoted display openers closed after the quote | 699.07µs |  |  | 699.07µs | 699.07µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 unclosed display opener lines | 293.15µs |  |  | 293.15µs | 293.15µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.071ms |  |  | 2.071ms | 2.071ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.40µs |  |  | 206.40µs | 206.40µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.761ms |  |  | 2.761ms | 2.761ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 unclosed inline openers on one line | 468.54µs |  |  | 468.54µs | 468.54µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 433.52µs |  |  | 433.52µs | 433.52µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 539.44µs |  |  | 539.44µs | 539.44µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 quoted display openers closed after the quote | 4.179ms |  |  | 4.179ms | 4.179ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 unclosed display opener lines | 1.507ms |  |  | 1.507ms | 1.507ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.181ms |  |  | 7.181ms | 7.181ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 932.66µs |  |  | 932.66µs | 932.66µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.386ms |  |  | 24.386ms | 24.386ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 unclosed inline openers on one line | 1.434ms |  |  | 1.434ms | 1.434ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.656ms |  |  | 3.656ms | 3.656ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.583ms |  |  | 2.583ms | 2.583ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.152ms |  |  | 3.152ms | 3.152ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.313ms |  |  | 3.313ms | 3.313ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.143ms |  |  | 21.143ms | 21.143ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.433ms |  |  | 22.433ms | 22.433ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.669ms |  |  | 1.669ms | 1.669ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.272ms |  |  | 3.272ms | 3.272ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.367ms |  |  | 10.367ms | 10.367ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.856ms |  |  | 1.856ms | 1.856ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.976ms |  |  | 2.976ms | 2.976ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 8.854ms |  |  | 8.854ms | 8.854ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 316.94µs |  |  | 316.94µs | 316.94µs | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.813ms |  |  | 2.813ms | 2.813ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 302.920ms |  |  | 302.920ms | 302.920ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.714ms |  |  | 12.714ms | 12.714ms | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.29µs |  |  | 2.29µs | 2.29µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 8.91µs |  |  | 8.91µs | 8.91µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 37.13µs |  |  | 37.13µs | 37.13µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.44µs |  |  | 6.44µs | 6.44µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 22.08µs |  |  | 22.08µs | 22.08µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.42µs |  |  | 62.42µs | 62.42µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 258.61µs |  |  | 258.61µs | 258.61µs | 1 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 100 selectors | 131.92µs |  |  | 131.92µs | 131.92µs | 1 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 1000 selectors | 269.18µs |  |  | 269.18µs | 269.18µs | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.164ms |  |  | 7.164ms | 7.164ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 44.550ms |  |  | 44.550ms | 44.550ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 474.919ms |  |  | 474.919ms | 474.919ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 689.47µs |  |  | 689.47µs | 689.47µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 874.37µs |  |  | 874.37µs | 874.37µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.388ms |  |  | 2.388ms | 2.388ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 655.39µs |  |  | 655.39µs | 655.39µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.377ms |  |  | 1.377ms | 1.377ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 11.059ms |  |  | 11.059ms | 11.059ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 601.27µs |  |  | 601.27µs | 601.27µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.040ms |  |  | 1.040ms | 1.040ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.608ms |  |  | 6.608ms | 6.608ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 349.98µs |  |  | 349.98µs | 349.98µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 438.68µs |  |  | 438.68µs | 438.68µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.687ms |  |  | 1.687ms | 1.687ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 38.98µs |  |  | 38.98µs | 38.98µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 53.74µs |  |  | 53.74µs | 53.74µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 288.39µs |  |  | 288.39µs | 288.39µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 784.20µs |  |  | 784.20µs | 784.20µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.053ms |  |  | 1.053ms | 1.053ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.552ms |  |  | 7.552ms | 7.552ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 148.34µs |  |  | 148.34µs | 148.34µs | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.293ms |  |  | 1.293ms | 1.293ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 646.88µs |  |  | 646.88µs | 646.88µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 271.98µs |  |  | 271.98µs | 271.98µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.349ms |  |  | 2.349ms | 2.349ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.202ms |  |  | 1.202ms | 1.202ms | 1 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 365.25µs |  |  | 365.25µs | 365.25µs | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 19.913ms |  |  | 19.913ms | 19.913ms | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 421.083ms |  |  | 421.083ms | 421.083ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 212.43µs |  |  | 212.43µs | 212.43µs | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.653ms |  |  | 1.653ms | 1.653ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 850.85µs |  |  | 850.85µs | 850.85µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 212.25µs |  |  | 212.25µs | 212.25µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 1.003ms |  |  | 1.003ms | 1.003ms | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 236.63µs |  |  | 236.63µs | 236.63µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.070ms |  |  | 1.070ms | 1.070ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 4.377ms |  |  | 4.377ms | 4.377ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 4.353ms |  |  | 4.353ms | 4.353ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 4.267ms |  |  | 4.267ms | 4.267ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.895ms |  |  | 3.895ms | 3.895ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 3.411ms |  |  | 3.411ms | 3.411ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.361ms |  |  | 3.361ms | 3.361ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.288ms |  |  | 3.288ms | 3.288ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 353.77µs |  |  | 353.77µs | 353.77µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 161.97µs |  |  | 161.97µs | 161.97µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.728ms |  |  | 1.728ms | 1.728ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.475ms |  |  | 2.475ms | 2.475ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 3.197ms |  |  | 3.197ms | 3.197ms | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 54.69µs |  |  | 54.69µs | 54.69µs | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 52.92µs |  |  | 52.92µs | 52.92µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 69.16µs |  |  | 69.16µs | 69.16µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.482ms |  |  | 1.482ms | 1.482ms | 1 |

informational; points come from different runners of the same class, so read trends, not single deltas.
