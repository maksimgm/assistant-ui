## aui-perf nightly record

_3 points · 2026-12-30T12:07:32.916Z to 2027-01-01T13:04:07.864Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.15.1_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 622.28µs |  |  | 555.26µs | 720.78µs | 3 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 948.41µs |  |  | 891.04µs | 1.115ms | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 18.09µs |  |  | 16.97µs | 22.93µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 191.20µs |  |  | 171.31µs | 244.98µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 2.939ms |  |  | 2.701ms | 3.746ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 80.18µs |  |  | 76.26µs | 106.98µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 734.08µs |  |  | 675.56µs | 939.93µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 2.909ms |  |  | 2.613ms | 3.734ms | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 7.23µs |  |  | 6.51µs | 8.13µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 61.44µs |  |  | 54.32µs | 72.69µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 239.70µs |  |  | 210.77µs | 290.70µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 87.71µs |  |  | 79.61µs | 145.28µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 54.05µs |  |  | 45.48µs | 101.29µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 54.43µs |  |  | 47.77µs | 93.41µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 251.77µs |  |  | 251.77µs | 348.78µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 61.60µs |  |  | 61.60µs | 71.60µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 503.84µs |  |  | 503.84µs | 772.20µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 7.82µs |  |  | 7.82µs | 10.53µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 64.13µs |  |  | 64.13µs | 86.26µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 513.90µs |  |  | 485.25µs | 668.90µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 4.354ms |  |  | 3.974ms | 5.245ms | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 17.367ms |  |  | 15.481ms | 20.707ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.193ms |  |  | 2.193ms | 3.004ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 77.382ms |  |  | 61.837ms | 86.617ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 10.995ms |  |  | 10.670ms | 13.301ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 214.42µs |  |  | 190.12µs | 259.19µs | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.095ms |  |  | 1.776ms | 2.454ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.334ms |  |  | 7.277ms | 9.783ms | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 234.82µs |  |  | 231.10µs | 278.89µs | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.923ms |  |  | 1.923ms | 2.425ms | 3 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 55.19µs |  |  | 55.19µs | 74.73µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 553.63µs |  |  | 553.63µs | 758.89µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.956ms |  |  | 2.956ms | 3.972ms | 3 |
| external-message-conversion › core: external message tool results › 100 matches | 86.09µs |  |  | 86.09µs | 118.34µs | 3 |
| external-message-conversion › core: external message tool results › 1000 matches | 877.01µs |  |  | 877.01µs | 1.228ms | 3 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.597ms |  |  | 4.597ms | 6.323ms | 3 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 48.59µs |  |  | 48.59µs | 67.37µs | 3 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 474.86µs |  |  | 474.86µs | 669.86µs | 3 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.481ms |  |  | 2.481ms | 3.459ms | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.21µs |  |  | 0.21µs | 0.28µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.37µs |  |  | 0.36µs | 0.49µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.22µs |  |  | 1.90µs | 2.51µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.74µs |  |  | 0.74µs | 0.98µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 4.51µs |  |  | 4.51µs | 6.56µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 42.40µs |  |  | 42.40µs | 61.94µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 113.23µs |  |  | 113.23µs | 148.12µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 628.70µs |  |  | 628.70µs | 846.83µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 quoted display openers closed after the quote | 460.65µs |  |  | 460.65µs | 699.07µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 2,000 unclosed display opener lines | 209.11µs |  |  | 209.11µs | 293.15µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.604ms |  |  | 1.604ms | 2.071ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 160.66µs |  |  | 160.66µs | 206.40µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.121ms |  |  | 2.121ms | 2.761ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 unclosed inline openers on one line | 368.87µs |  |  | 368.87µs | 468.54µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 334.28µs |  |  | 334.28µs | 433.52µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 382.78µs |  |  | 382.78µs | 539.44µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 quoted display openers closed after the quote | 2.988ms |  |  | 2.988ms | 4.179ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 2,000 unclosed display opener lines | 1.074ms |  |  | 1.074ms | 1.507ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.635ms |  |  | 5.635ms | 7.181ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 761.92µs |  |  | 761.92µs | 932.66µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.539ms |  |  | 15.539ms | 24.386ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 unclosed inline openers on one line | 1.061ms |  |  | 1.061ms | 1.434ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.712ms |  |  | 2.712ms | 3.656ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.831ms |  |  | 1.831ms | 2.583ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.401ms |  |  | 2.401ms | 3.152ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.526ms |  |  | 2.526ms | 3.313ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 16.957ms |  |  | 16.957ms | 21.143ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 18.175ms |  |  | 18.175ms | 22.433ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.125ms |  |  | 1.125ms | 1.669ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.228ms |  |  | 2.228ms | 3.272ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.788ms |  |  | 7.788ms | 10.367ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.576ms |  |  | 1.576ms | 1.856ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.119ms |  |  | 2.119ms | 2.976ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.804ms |  |  | 6.804ms | 8.854ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 250.05µs |  |  | 250.05µs | 316.94µs | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.244ms |  |  | 2.244ms | 2.813ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 221.724ms |  |  | 221.724ms | 302.920ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.828ms |  |  | 10.828ms | 12.714ms | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.86µs |  |  | 1.75µs | 2.29µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.28µs |  |  | 6.26µs | 9.28µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 36.86µs |  |  | 31.46µs | 37.13µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.36µs |  |  | 6.44µs | 7.36µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.86µs |  |  | 18.63µs | 22.08µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 63.71µs |  |  | 61.10µs | 63.71µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 234.82µs |  |  | 208.80µs | 258.61µs | 3 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 100 selectors | 76.50µs |  |  | 68.04µs | 131.92µs | 3 |
| store-selector-wake › store: one client write wakes N selectors that bail out › 1000 selectors | 204.86µs |  |  | 204.86µs | 269.18µs | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.781ms |  |  | 4.781ms | 7.164ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 29.440ms |  |  | 25.772ms | 44.550ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 387.393ms |  |  | 327.079ms | 474.919ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 448.34µs |  |  | 429.49µs | 689.47µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 615.86µs |  |  | 615.86µs | 874.37µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 1.873ms |  |  | 1.873ms | 2.424ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 462.18µs |  |  | 462.18µs | 655.39µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.050ms |  |  | 1.050ms | 1.377ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 13.371ms |  |  | 9.159ms | 13.371ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 390.75µs |  |  | 390.75µs | 601.27µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 702.76µs |  |  | 702.76µs | 1.040ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.920ms |  |  | 5.379ms | 6.608ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 226.19µs |  |  | 188.59µs | 349.98µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 305.10µs |  |  | 305.10µs | 438.68µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.413ms |  |  | 1.413ms | 1.772ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 19.27µs |  |  | 18.50µs | 38.98µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 33.01µs |  |  | 32.24µs | 53.74µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 202.33µs |  |  | 202.33µs | 288.39µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 520.84µs |  |  | 520.84µs | 784.20µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 760.83µs |  |  | 760.83µs | 1.053ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.954ms |  |  | 5.724ms | 7.552ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 119.88µs |  |  | 119.88µs | 148.34µs | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.083ms |  |  | 1.083ms | 1.293ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 552.14µs |  |  | 552.14µs | 646.88µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 221.96µs |  |  | 213.76µs | 271.98µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.980ms |  |  | 1.962ms | 2.349ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 996.16µs |  |  | 984.61µs | 1.202ms | 3 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 256.47µs |  |  | 256.47µs | 365.25µs | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.694ms |  |  | 15.707ms | 19.913ms | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 264.137ms |  |  | 264.137ms | 421.083ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 166.41µs |  |  | 158.12µs | 212.43µs | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.406ms |  |  | 1.268ms | 1.653ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 713.15µs |  |  | 656.91µs | 850.85µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 169.55µs |  |  | 169.55µs | 212.25µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 831.30µs |  |  | 831.30µs | 1.003ms | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 191.90µs |  |  | 191.90µs | 236.63µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 871.58µs |  |  | 871.58µs | 1.070ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.811ms |  |  | 2.806ms | 4.377ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.851ms |  |  | 2.851ms | 4.353ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.771ms |  |  | 2.771ms | 4.267ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.763ms |  |  | 2.763ms | 3.895ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.700ms |  |  | 1.700ms | 3.411ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.504ms |  |  | 2.504ms | 3.361ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.503ms |  |  | 2.503ms | 3.288ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 222.09µs |  |  | 199.64µs | 353.77µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 108.19µs |  |  | 108.19µs | 161.97µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.338ms |  |  | 1.338ms | 1.728ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.858ms |  |  | 1.858ms | 2.475ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.279ms |  |  | 2.279ms | 3.197ms | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 37.03µs |  |  | 35.58µs | 54.69µs | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 39.78µs |  |  | 38.29µs | 52.92µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 64.95µs |  |  | 64.95µs | 69.16µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.143ms |  |  | 1.143ms | 1.482ms | 3 |

informational; points come from different runners of the same class, so read trends, not single deltas.
