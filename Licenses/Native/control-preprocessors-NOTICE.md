# CPU preprocessor sources

Lineart/AnimeLineart network definitions adapted from HuggingFace controlnet_aux (Apache-2.0), revision b1aac318b15c4e65a21bc516dc236ad4bf593d46, originally ControlNet/Anime2Sketch. Upstream network definitions are retained; Toki replaces tensor rearrange with equivalent permute, enforces CPU-only/weights_only loading, pinned local files, geometry and cancellation via the owned worker. No upstream automatic-download detector wrappers are copied.

Person detection and body fallback from OpenCV Zoo (Apache-2.0), revision 47534e27c9851bb1128ccc0102f1145e27f23f98; Toki uses local ONNX paths, compact equivalent anchor grids, xywh NMS and only the screen landmarks and confidence outputs. The default pose map uses the DWPose whole-body estimator with MediaPipe person boxes. See DWPOSE-NOTICE.txt. No YOLOX or separate hand models are bundled. The body fallback uses MediaPipe landmarks. This is not the CMU OpenPose backend or a claim of perfect anime pose detection.

Source: https://github.com/huggingface/controlnet_aux and https://github.com/opencv/opencv_zoo . Model checkpoint terms are separate: lllyasviel/Annotators declares other; no commercial qualification claimed. OpenCV model files are Apache-2.0. No model weights are distributed in source/EXE.
