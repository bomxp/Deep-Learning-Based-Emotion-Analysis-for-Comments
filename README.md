Final project: Deep Learning-Based Emotion Analysis for Comments

1. Đầu vào là gì?
Bình luận văn bản (text comment) từ Reddit
Dưới dạng chuỗi (string), ví dụ:
"I can't believe how amazing this turned out!"

2. Đầu ra là gì?
- Nhãn cảm xúc thuộc 1 hoặc nhiều trong 28 lớp (27 cảm xúc + Neutral)
- Là bài toán multi-label classification

['joy', 'surprise'] hoặc ['neutral']

3. Mô hình có bao nhiêu lớp?
Tùy thiết kế, ví dụ với mô hình dùng BERT + Classifier, có thể:

1 lớp BERT (pretrained encoder)
1 lớp dropout
1 hoặc 2 lớp Dense cuối:
BERT → Dropout → Dense(28, activation="sigmoid")

=> Tổng cộng: 3–4 lớp chính nếu fine-tune nhẹ.

4. Dữ liệu lấy ở đâu?
Từ GoEmotions Dataset
Kaggle: https://www.kaggle.com/datasets/debarshichanda/goemotions
Dữ liệu được lấy từ các bình luận trên Reddit.

5. Kích thước dữ liệu thế nào?
Tập dữ liệu	Số mẫu
Train		43,410
Validation	5,426
Test		5,427
Tổng cộng	58,009 comments

Mỗi comment có tối đa 30 tokens
Dữ liệu được gán nhãn bởi con người (human-annotated)

6. Dữ liệu có được public không?
Có
GoEmotions là một corpus (ngữ liệu) công khai (open-source) được phát hành bởi Google AI.
Được sử dụng rộng rãi trong nghiên cứu học máy và xử lý ngôn ngữ tự nhiên.

7. Thuật toán xử lý là gì?
Mô hình chính: fine-tuning BERT (transformer encoder)

Sử dụng:
BERT để trích xuất ngữ cảnh văn bản
Sigmoid activation cho multi-label classification
Binary Cross Entropy loss

8. Có những options nào khác để xử lý không?
Mô hình					Đặc điểm
BERT					Chính xác cao, học ngữ cảnh mạnh
DistilBERT				Nhẹ hơn BERT, phù hợp máy yếu
CNN / BiLSTM			Truyền thống hơn, dễ tùy biến
TF-IDF + Logistic/SVM	Baseline đơn giản, ít tài nguyên
RoBERTa, XLNet			Các biến thể của BERT, hiệu quả cao hơn

9. So sánh các options đó
Model				Accuracy		Tốc độ		Yêu cầu RAM/GPU		Ưu điểm
BERT				✅✅✅			❌			Cao					Hiệu quả cao nhất
DistilBERT			✅✅			✅✅		Trung bình			Trade-off giữa hiệu năng & tốc độ
CNN/LSTM			✅				✅✅		Thấp				Dễ triển khai
SVM + TF-IDF		⚠️				✅✅✅		Thấp				Dùng làm baseline đơn giản

10. Tinh chỉnh siêu tham số (Hyperparameter tuning)
Tham số	Mô tả			Giá trị 					gợi ý
Learning rate			Tốc độ học					2e-5, 3e-5, 5e-5
Batch size				Số lượng mẫu mỗi batch		16, 32
Epochs					Số vòng lặp huấn luyện		3 đến 10
Dropout rate			Tránh overfitting			0.1 – 0.5
Max sequence length		Độ dài văn bản tối đa		30

📌 Có thể dùng Optuna, Ray Tune hoặc Grid Search để tối ưu tự động.



