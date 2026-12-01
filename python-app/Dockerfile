FROM python:3.12-slim

# 升级系统包,修复底层漏洞
RUN apt-get update && \
    apt-get install -y --no-install-recommends libzstd1 && \
    apt-get upgrade -y && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8000

CMD ["python","-u","app.py"]

